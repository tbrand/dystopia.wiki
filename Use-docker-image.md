Dystopia has docker image on [Docker Hub](https://hub.docker.com/r/tbrand/dystopia).
You do not have to build and install by yourself but use the image instead.

```bash
docker pull tbrand/dystopia:latest
```

## How to run gateway
```bash
docker run -d -p 2888:2888 tbrand/dystopia gateway -a 0.0.0.0:2888 -c <'IP:Port' of Cloud>
```

You need to replace `<'IP:Port' of Cloud>` like `3.112.20.191:2777`

## How to run node
```bash
docker run -d -p 3000:3000 tbrand/dystopia node -a 0.0.0.0:3000 -c <'IP:Port' of Cloud> -g [Your global IP]:3000
```

You need to replace `<'IP:Port' of Cloud>` like `3.112.20.191:2777`.

## How to run cloud
```bash
docker run -d -p 2777:2777 tbrand/dystopia cloud -a 0.0.0.0:2777
```

### Using PostgreSQL
```bash
docker run -d -p 2777:2777 -e DATABASE_URL="postgres://[user]:[pass]@[host]:[port]/[database]" tbrand/dystopia cloud -a 0.0.0.0:2777
```