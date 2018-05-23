# How to set up the development environment:

## Prerequisites
- [Python 3.6.5+](https://www.python.org)
- [Pip 10.0+](https://bootstrap.pypa.io/get-pip.py)
- [Pipenv 2018+](https://docs.pipenv.org/)
- [rethinkdb 2.3.6+](https://rethinkdb.com/docs/install/)

### Hosts file

Put these values in your hosts file:

```
<your local ip>    pythondiscord.local
<your local ip>    api.pythondiscord.local
<your local ip>    wiki.pythondiscord.local
<your local ip>    staff.pythondiscord.local
```

You will typically find the hosts file here: `C:\Windows\System32\drivers\etc\hosts` or here: `/etc/hosts`

> You need administrative or root privileges to edit a `hosts` file.

### Configure the RethinkDB database

Regardless of whether you use Windows, Linux or Macintosh, RethinkDB will still function.<br />
You only require these settings in your config file:

```bash
# /etc/rethinkdb/instances.d/rethinkdb.conf
bind=127.0.0.1
driver-port=28015
http-port=28010
```

Look around [RethinkDB's website](https://rethinkdb.com/docs/install/) for further guidance specific to your OS.

You can confirm the database is running by visiting `http://127.0.0.1:28010` to view the RethinkDB management interface.

### Environment variables

Run these commands to set environment variables on most Unix-like OSs:

```bash
export LOG_LEVEL=DEBUG
export SERVER_NAME="pythondiscord.local"
export WEBPAGE_PORT="80"
export WEBPAGE_SECRET_KEY="123456789abcdefghijklmn"
export RETHINKDB_HOST="127.0.0.1"
export RETHINKDB_PORT="28015"
export RETHINKDB_DATABASE="database"
export RETHINKDB_TABLE="table"
export BOT_API_KEY="abcdefghijklmnopqrstuvwxyz"
```

on Windows:

```cmd
setx LOG_LEVEL DEBUG
setx SERVER_NAME "pythondiscord.local"
setx WEBPAGE_PORT "80"
setx WEBPAGE_SECRET_KEY "123456789abcdefghijklmn"
setx RETHINKDB_HOST "127.0.0.1"
setx RETHINKDB_PORT "28015"
setx RETHINKDB_DATABASE "database"
setx RETHINKDB_TABLE "table"
setx BOT_API_KEY "abcdefghijklmnopqrstuvwxyz"
```

If your IDE supports setting environment variables, look up the appropriate guide. 

### Install prerequisites!
```
pipenv sync --dev
```

### Run the app!

```
python3.6 app.py
pipenv run start
```

### Run unit tests!
```
pipenv run test
```
### Run lint!
```
pipenv run lint
```
