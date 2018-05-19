This page describes how to use docker and docker-compose to run the site and database

This documentation only follows debian based distributions.

### Install Docker

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
apt-get update
apt-get install -y docker-ce

docker --version
    Docker version 18.03.0-ce, build 0520e24

pipenv run build
docker run pythondiscord/site
```

### Install Docker-compose

```bash
curl -L https://github.com/docker/compose/releases/download/1.20.0-rc1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

docker-compose --version
    docker-compose version 1.20.0-rc1, build 86428af
```

### Run the containers

```
docker-compose up
    Starting vagrant_pdrdb_1 ... done
    Recreating vagrant_pdweb_1 ... done
    Attaching to vagrant_pdrdb_1, vagrant_pdweb_1
    pdrdb_1  | WARNING: ignoring --server-name because this server already has a name.
    pdrdb_1  | Running rethinkdb 2.3.6 (GCC 6.4.0)...
    pdrdb_1  | Running on Linux 4.4.0-116-generic x86_64
    pdrdb_1  | Loading data from directory /data
    pdrdb_1  | warn: Cache size does not leave much memory for server and query overhead (available memory: 316 MB).
    pdrdb_1  | warn: Cache size is very low and may impact performance.
    pdrdb_1  | Listening for intracluster connections on port 29015
    pdrdb_1  | Listening for client driver connections on port 28016
    pdrdb_1  | Listening for administrative HTTP connections on port 28011
    pdrdb_1  | Listening on cluster addresses: 127.0.0.1, 172.19.0.2
    pdrdb_1  | Listening on driver addresses: 127.0.0.1, 172.19.0.2
    pdrdb_1  | Listening on http addresses: 127.0.0.1, 172.19.0.2
    pdrdb_1  | Server ready, "pdrdb" 7f23889a-1243-4c6b-bb86-36c122e251e1
    pdweb_1  | [2018-03-10 14:33:57 +0000] [5] [INFO] Starting gunicorn 19.7.1
    pdweb_1  | [2018-03-10 14:33:57 +0000] [5] [INFO] Listening at: http://0.0.0.0:80 (5)
    pdweb_1  | [2018-03-10 14:33:57 +0000] [5] [INFO] Using worker: geventwebsocket.gunicorn.workers.GeventWebSocketWorker
    pdweb_1  | [2018-03-10 14:33:57 +0000] [8] [INFO] Booting worker with pid: 8

    Gracefully stopping... (press Ctrl+C again to force)
    Stopping vagrant_pdweb_1 ... done
    Stopping vagrant_pdrdb_1 ... done
```
