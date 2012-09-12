# Backup
Backing up a CRM install involves backing up both the database and any media
uploaded.

## Backing up the database
Backing up and restoring a MySQL database is covered in the
[[MySQL|http://dev.mysql.com/doc/refman/5.5/en/backup-and-recovery.html]]
documentation. You can use [[mysqldump|http://dev.mysql.com/doc/refman/5.5/en/using-mysqldump.html]]
to create a backup.

```bash
mysqldump -p --opt crm > crm.sql
```

## Backing up media uploads
Uploaded media is stored in `data/media`. Any backup just needs to preserve
the contents of that directory. You can create a tarball of the directory with
```bash
tar czvf media.tar.gz data/media
```

## Automated Backups
CRM includes a shell script that automates a complete backup.
You will need to edit `scripts/backup.sh` with the values for your installation.

The backup script is written to create nightly tarballs using the date as the
filename. To save hard drive space, it purges old snapshots. If you have a tape
backup system in place, be sure to add this location to your dailies.

```bash
#!/bin/bash
# Creates a tarball containing a full snapshot of the data in the site
MYSQLDUMP=/usr/local/mysql/bin/mysqldump
BACKUP_DIR=/var/www/backups/crm
APPLICATION_HOME=/var/www/sites/crm

MYSQL_DBNAME=crm
MYSQL_USER=username
MYSQL_PASS=password

# How many days worth of tarballs to keep around
num_days_to_keep=5
```

Most linux systems have a `/etc/cron.daily` directory.
You should be able to just copy `scripts/backup.sh` to `/etc/cron.daily`
and make it executable.

```bash
cp scripts/backup.sh /etc/cron.daily/crm
chmod +x /etc/cron.daily/crm
```

# Restore
## Restoring the database

You can use [[mysql|http://dev.mysql.com/doc/refman/5.5/en/reloading-sql-format-dumps.html]]
to restore data from a dump.

```bash
mysql -p crm < crm.sql
```

## Restoring the media uploads
If you've got a tarball of media, you can uncompress it with
```bash
tar xzvf media.tar.gz
```
To restore it you just have to put the old files back into place in your installation.
```bash
cp -R media data/media
```

Depending on your Apache setup, after restoring the media, you may need to
adjust permissions on the newly-restored files before Apache will serve them
again.
```bash
chown -R apache data/media
```

## Restoring from automated backups
If you're using the backup script to do automated nightly backups, you can
restore one of the nightlies by uncompressing it, restoring the database, and
putting the media back in place.
