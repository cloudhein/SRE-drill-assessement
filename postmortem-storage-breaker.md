# Post-Mortem: storage-breaker disk full (`/health` unhealthy)

**Status:** Resolved
**Host:** `ip-172-31-10-241` (EC2, ap-southeast-1)
**Service:** `storage-breaker` (uvicorn/FastAPI, 127.0.0.1:3000, behind nginx)

---

## Summary

The `storage-breaker` `/health` endpoint returned `unhealthy` while the process
stayed running. Root cause: the application log
`/var/log/storage-breaker/application.log` grew to **6.3 GB** and filled the
**8.7 GB root volume to 100%**. With no free space on `/`, the app could not
function normally and reported unhealthy.

## Impact

- `/health` returned `unhealthy` (silent degradation — no process crash).
- Root filesystem at 100%, putting the whole host at risk, not just this service.
- No data loss.

## Root Cause

Unbounded application logging with no rotation and no size cap. On a small root
volume with logs on `/`, a single log file consumed all free space on ec2 instance of python application.Evidence of
the write rate: the 6.3 GB log compressed to **22 MB** (~285:1), indicating the
file was dominated by repeated log lines.

## Resolution 

#### Short term Solution


##### Copy the application log files from ec2 instance to local disk and compress & copy to s3 bucket as a backup solution

**Backup first (no local disk needed on the full host):**
```bash
# from local machine
scp -C -i ~/.ssh/harry-sg.pem ubuntu@<ec2-host>:/var/log/storage-breaker/application.log /tmp/application-backup.log
gzip -c application-backup.log > application-backup-2026-07-20.log.gz      # 6.3G -> 22M
aws s3 cp application-backup-2026-07-20.log.gz s3://storage-breaker-logs-sg
```

##### Turncate the applcation log files on ec2 instance

**Reclaim space (log holds fd open, so truncate not rm):**
```bash
truncate -s 0 /var/log/storage-breaker/application.log
rm -f /var/log/storage-breaker/.application.log.swp
```
Result: `/` dropped from 100% to 38%; `/health` returned `{"status":"healthy"}`.

**Result Output**
```Result Output
ls -lh application.log 
-rw-rw-r-- 1 ubuntu ubuntu 728M Jul 20 16:00 application.log
```

```
df -Th
Filesystem      Type      Size  Used Avail Use% Mounted on
/dev/root       ext4      8.7G  3.2G  5.5G  38% /
tmpfs           tmpfs     456M     0  456M   0% /dev/shm
tmpfs           tmpfs     183M   17M  166M  10% /run
tmpfs           tmpfs     5.0M     0  5.0M   0% /run/lock
efivarfs        efivarfs  128K  3.3K  120K   3% /sys/firmware/efi/efivars
/dev/nvme0n1p16 ext4      881M  163M  657M  20% /boot
/dev/nvme0n1p15 vfat      105M  6.2M   99M   6% /boot/efi
tmpfs           tmpfs      92M   12K   92M   1% /run/user/1000
```
```
curl -s http://127.0.0.1/health
{"status":"healthy"}
```

## Prevention

### Long term solution

Log rotation with S3 upload — `/etc/logrotate.d/storage-breaker`:
```
/var/log/storage-breaker/application.log {
    su ubuntu ubuntu
    size 100M
    rotate 5
    compress
    missingok
    notifempty
    copytruncate
    dateext
    dateformat -%Y%m%d-%H%M%S
    lastaction
        BUCKET="s3://storage-breaker-logs-sg"
        HOST="$(hostname)"
        for f in /var/log/storage-breaker/application.log-*.gz; do
            [ -f "$f" ] || continue
            aws s3 cp "$f" "$BUCKET/storage-breaker/$HOST/$(basename "$f")" \
                --only-show-errors && touch "$f.uploaded"
        done
    endscript
}
```

Run every 5 minutes (system logrotate only runs daily — too slow for this write rate):
```bash
sudo crontab -e
*/5 * * * * /usr/sbin/logrotate /etc/logrotate.d/storage-breaker --state /var/lib/logrotate/storage-breaker.state
```

Verified: rotated `.gz` files upload to S3, disk holds steady at ~39%.

Notes:
- `copytruncate` — app keeps writing to same fd, no restart/reopen needed.
- `--state` — dedicated state file so the 5-min job and daily system run don't collide.
- Backup and rotated files land at different S3 prefixes (bucket root vs
  `storage-breaker/<host>/`).


## Lessons Learned

- Process "running" ≠ service healthy; the signal was in `df`, not `journalctl`.
- Unbounded logs on a small root volume are a latent host-wide outage.
- Rotation frequency must match write rate — daily is useless for a log growing
  hundreds of MB in minutes.
