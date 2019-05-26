# Joining to our public cloud

**Public gateway is not managed for now.**
**Please construct network on local PC.**

**The documents are deprecated.**

---

If you have any idle computing resources on public cloud such as AWS or GCP, please join our public cloud!
We already have a public cloud on

```
3.112.20.191:2888
```

## Command to join to the cloud

This section assumes you have an instance on public cloud which have a global address on `a.b.c.d`.
Please open a inbound port on 3000. "Security Group" manages it if you use AWS.

```bash
docker run -d -p 3000:3000 --name dytp-node tbrand/dystopia \
  node -a 0.0.0.0:3000 -c 3.112.20.191:2777 -g a.b.c.d:3000
```

`3.112.20.191:2777` is a global address of our public cloud and `a.b.c.d:3000` is yours.

You could check the logs by this command.
```bash
docker logs -f dytp-node
```

Thanks for your joining!