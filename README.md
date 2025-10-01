# Table of Contents
* [Docker PG Backup](#docker-pg-backup)
   * [About This Fork](#about-this-fork)
   * [Getting the image](#getting-the-image)
   * [Running the image](#running-the-image)
   * [Specifying environment variables](#specifying-environment-variables)
       * [Filename format](#filename-format)
   * [Backing up to S3 bucket](#backing-up-to-s3-bucket)
   * [Mounting Configs](#mounting-configs)
   * [Restoring](#restoring)
       * [Restore from file based backups](#restore-from-file-based-backups)
       * [Restoring from S3 bucket](#restoring-from-s3-bucket)
   * [Credits](#credits)

# Docker PG Backup

A simple docker container that runs PostgreSQL backups.
It is primarily intended to be used with the official [postgres](https://hub.docker.com/_/postgres)
docker image. By default, it will create a backup once per night (at 23h00) in a
nicely ordered directory by a year / month.

* Docker Hub: [https://hub.docker.com/r/mars22/pg-backup](https://hub.docker.com/r/mars22/pg-backup)
* GitHub: https://github.com/mars22/docker-pg-backup

## About This Fork

This project is a fork of the excellent [kartoza/docker-pg-backup](https://github.com/kartoza/docker-pg-backup) project.

**Key changes in this fork:**
- Updated to use official PostgreSQL 18 image instead of kartoza/postgis
- Removed PostGIS-specific dependencies (PostGIS extension support remains available via `WITH_POSTGIS` flag)
- Simplified configuration with focus on standard PostgreSQL backups

**Original project credits:**
- Original repository: [kartoza/docker-pg-backup](https://github.com/kartoza/docker-pg-backup)
- Created and maintained by the Kartoza team
- See [Credits](#credits) section for original authors

## Getting the image

There are various ways to get the image onto your system:

The preferred way (but using most bandwidth for the initial image) is to
get our docker trusted build like this:

```
docker pull mars22/pg-backup:${POSTGRES_MAJOR_VERSION}
```

Where the environment variable is:
```
POSTGRES_MAJOR_VERSION=18
```

We highly suggest that you use a tagged image that matches the PostgreSQL image you are running i.e.
(mars22/pg-backup:18 for backing up postgres:18 DB). The
latest tag may change and may not successfully back up your database.


To build the image yourself do:

```
git clone https://github.com/mars22/docker-pg-backup.git
cd docker-pg-backup
./build.sh # It will build the latest version corresponding the latest PostgreSQL version
```

## Running the image


To create a running container do:

```
POSTGRES_MAJOR_VERSION=18
docker run --name "db" -p 25432:5432 -e POSTGRES_PASSWORD=docker -d -t postgres:${POSTGRES_MAJOR_VERSION}
docker run --name="backups" --link db:db -v `pwd`/backups:/backups -d mars22/pg-backup:${POSTGRES_MAJOR_VERSION}
```

## Specifying environment variables


You can also use the following environment variables to pass a
username and password etc for the database connection.

* `POSTGRES_USER` if not set, defaults to : docker
* `POSTGRES_PASS` if not set, defaults to : docker
* `POSTGRES_PORT` if not set, defaults to : 5432
* `POSTGRES_HOST` if not set, defaults to : db
* `ARCHIVE_FILENAME` you can use your specified filename format here, default to empty, which
means it will use default filename format.
* `DBLIST` a space-separated list of databases for backup, e.g. `gis data`. Default is all
databases.
* `REMOVE_BEFORE` remove all old backups older than specified amount of days, e.g. `30` would
only keep backup files younger than 30 days. Default: no files are ever removed.
* `MIN_SAVED_FILE` if set, it ensures that we keep at least this amount of files. For instance, if we
choose `20`, we will at least keep 20 backups even if they are older than `REMOVE_BEFORE`. Default: set to 0.
* `DUMP_ARGS` The default dump arguments based on official
  [PostgreSQL Dump options](https://www.postgresql.org/docs/18/app-pgdump.html).
* `RESTORE_ARGS` Additional restore commands based on official [PostgreSQL restore](https://www.postgresql.org/docs/18/app-pgrestore.html)
* `STORAGE_BACKEND` The default backend is to store the backup files. It can either
  be `FILE` or `S3`(Example minio or amazon bucket) backends.
* `DB_TABLES` A boolean variable to specify if the user wants to dump the DB as individual tables.
  Defaults to `No`
* `CRON_SCHEDULE` specifies the cron schedule when the backup needs to run. Defaults to
midnight daily.
* `DB_DUMP_ENCRYPTION` boolean value specifying if you need the backups to be encrypted.
* `RUN_ONCE` useful to run the container as a once off job and exit. Useful in Kubernetes context

**Note** To avoid interpolation issues with the env variable `${CRON_SCHEDULE}` you will
need to provide the variable as a quoted string i.e ${CRON_SCHEDULE}='*/1 * * * *'
or ${CRON_SCHEDULE}="*/1 * * * *"

Here is a more typical example using [docker-compose](https://github.com/mars22/docker-pg-backup/blob/master/docker-compose.yml):


### Filename format

The default backup archive generated will be stored in the `/backups` directory
(inside the container):

```
/backups/$(date +%Y)/$(date +%B)/${DUMPPREFIX}_${DB}.$(date +%d-%B-%Y).dmp
```

As a concrete example, with `DUMPPREFIX=PG` and if your postgres has DB name `gis`.
The backup archive would be something like:

```
/backups/2019/February/PG_gis.17-February-2019.dmp
```

If you specify `ARCHIVE_FILENAME` instead (default value is empty). The
filename will be fixed according to this prefix.
Let's assume `ARCHIVE_FILENAME=latest`
The backup archive would be something like

```
/backups/latest.gis.dmp
```

## Backing up to S3 bucket
The script uses [s3cmd](https://s3tools.org/s3cmd) for backing up files to S3 bucket.

* `ACCESS_KEY_ID` Access key for the bucket
* `SECRET_ACCESS_KEY` Secret Access key for the bucket
* `DEFAULT_REGION` Defaults to 'us-west-2'
* `HOST_BASE`
* `HOST_BUCKET`
* `SSL_SECURE` The determines if the S3 bucket is
* `BUCKET` Indicates the bucket name that will be created.

You can read more about configuration options for [s3cmd](https://s3tools.org/s3cmd-howto)

For a typical usage of this look at the [docker-compose-s3.yml](https://github.com/mars22/docker-pg-backup/blob/master/docker-compose-s3.yml)

## Mounting Configs

The image supports mounting the following configs:
* `s3cfg` when backing to `S3` backend
* backup-cron for any custom configuration you need to specify in the file.

An environment variable `${EXTRA_CONFIG_DIR}` controls the location of the folder.

If you need to mount [s3cfg](https://gist.github.com/greyhoundforty/a4a9d80a942d22a8a7bf838f7abbcab2) file. You can
run the following:

```
-e ${EXTRA_CONFIG_DIR}=/settings
-v /data:/settings
```
Where `s3cfg` is located in `/data`

## Restoring

The image provides a simple restore script. There are two ways to restore files based on the
location of the backup files.
* Restore from file based backups.
* Restore from cloud based backups.

### Restore from file based backups

You need to specify some environment variables first:

 * `TARGET_DB` The db name to restore
 * `WITH_POSTGIS` Optional, set to 1 to generate POSTGIS extension along with the restore process (for PostGIS-enabled databases only)
 * `TARGET_ARCHIVE` The full path of the archive to restore

**Note:** The restore script will try to delete the `TARGET_DB` if it matches an existing database,
so make sure you know what you are doing.
Then it will create a new one and restore the content from `TARGET_ARCHIVE`

It is generally a good practice to restore into an empty new database and then manually
drop and rename the databases.

i.e. if your original database is named `gis`, you can restore it into a new database called
`gis_restore`

 If you specify these environment variables using docker-compose.yml file,
 then you can execute a restore process like this:

 ```
 docker-compose exec dbbackups /backup-scripts/restore.sh
 ```

### Restoring from S3 bucket
The script uses [s3cmd](https://s3tools.org/s3cmd) for restoring files S3 bucket to a postgresql database.

To restore from S3 bucket, first you have to exec into your running container. You have to launch the /backup-scripts/restore.sh with two parameters
- the first parameter is the target date that you want to restore: ex "2023-03-24" for the 24th March 2023.
- the second parameter is for the database name you want your backup to be restored: ex "vaultdb"

You can read more about configuration options for [s3cmd](https://s3tools.org/s3cmd-howto)

For a typical usage of this look at the [docker-compose-s3.yml](https://github.com/mars22/docker-pg-backup/blob/master/docker-compose-s3.yml)


## Credits

**Original Project Authors (Kartoza):**

Tim Sutton (tim@kartoza.com)

Admire Nyakudya (admire@kartoza.com)

Rizky Maulana (rizky@kartoza.com)

**Fork Maintainer:**

mars22
