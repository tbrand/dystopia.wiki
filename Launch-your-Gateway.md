# Launch your Gateway

You need to setup your own Gateway to protect from trackers since Gateway is the only component which decides the routes. You need docker and public cloud (We already have one) for this.

Execute the command.
```bash
docker run -d -p 2888:2888 --name dytp-gateway tbrand/dystopia gateway -a 0.0.0.0:2888 -c 3.112.20.191:2777
```

`3.112.20.191:2777` is our public cloud. Cloud tell the registered nodes to your gateway.

You can see the logs by this command.

```bash
docker logs -f dytp-gateway
```

If it successfully launched, you could use it as usual proxy.
```bash
curl https://google.com -x [Your gateway's IP]:2888 -L
```

If you run the docker on your local PC, it should be
```bash
curl https://google.com -x 127.0.0.1:2888 -L
```