# How to set up the development environment

## Prerequisites
- [Python 3.6+](https://www.python.org)
- [Pip 9.0+](https://bootstrap.pypa.io/get-pip.py)
- [rethinkdb 2.3.6+](https://rethinkdb.com/docs/install/)

### Hosts file

Put these values in your hosts file

```bash
<your local ip>    pysite.local
<your local ip>    api.pysite.local
```

you will typically find the hosts file here: `C:\Windows\System32\drivers\etc\hosts` or here `/etc/hosts`

> You need administrative or root privileges to edit a `hosts` file

### Configure the rethinkdb database

Regardless of wether you use windows, linux, Macintosh, rethinkdb will work.
you only require these settings in your config file.

```bash
# /etc/rethinkdb/instances.d/rethinkdb.conf
bind=127.0.0.1
driver-port=28016
http-port=28010
```

Look around [rethinkdb's website](https://rethinkdb.com/docs/install/) for further guidance specific to your OS.

you can confirm the database is running by going to `http://127.0.0.1:28010` to view the rethinkdb management interface.

### Environment variables
Run these commands to set environment variables on most Unix-like OS's:
```
export LOG_LEVEL=DEBUG
export SERVER_NAME="pysite.local"
export WEBPAGE_PORT="80"
export WEBPAGE_SECRET_KEY="123456789abcdefghijklmn"
export RETHINKDB_HOST="127.0.0.1"
export RETHINKDB_PORT="28016"
export RETHINKDB_DATABASE="database"
export RETHINKDB_TABLE="table"
export BOT_API_KEY="abcdefghijklmnopqrstuvwxyz"
```

on Windows

```
setx LOG_LEVEL DEBUG
setx SERVER_NAME "pysite.local"
setx WEBPAGE_PORT "80"
setx WEBPAGE_SECRET_KEY "123456789abcdefghijklmn"
setx RETHINKDB_HOST "127.0.0.1"
setx RETHINKDB_PORT "28016"
setx RETHINKDB_DATABASE "database"
setx RETHINKDB_TABLE "table"
setx BOT_API_KEY "abcdefghijklmnopqrstuvwxyz"
```

If your IDE supports setting environment variables, use google to find the appropriate guide for setting that up.

# Install prerequisites!
```
python3.6 -m pip install -r requirements.txt
python3.6 -m pip install -r requirements-ci.txt
```

# Run the app!

```
python3.6 app.py
```

# Run unit tests!
```
python3.6 app_test.py --cov .
```
# Run lint!
```
snekchek
```
