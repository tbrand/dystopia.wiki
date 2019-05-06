# Getting started

Here we show how to construct dystopia network on **your local PC**.
The steps using built binaries but you could use docker images as well.

As a first step, you need Dystopia's binary with all features.
Follow [this](https://github.com/tbrand/dystopia/wiki/Build-and-Install) step.

## Cloud

First you need [cloud](https://github.com/tbrand/dystopia/wiki/Component:-Cloud) which manages nodes and serve them to gateways.

```bash
./target/debug/dytp cloud
```

It listens on 127.0.0.1:2777 by default.

## Gateway

Launch [gateway](https://github.com/tbrand/dystopia/wiki/Component:-Gateway) which decides the routes and send the request to nodes.

```bash
./target/debug/dytp gateway
```

It listens on 127.0.0.1:2888 and connect to the cloud on 127.0.0.1:2777.
If you specify a cloud, use `-c` option like this.

```
./target/debug/dytp gateway -c 127.0.0.1:2777
```

## Nodes

You need 3 nodes at least. Execute following commands on separate terminals.

```bash
./target/debug/dytp node -a 127.0.0.1:3000 -g 127.0.0.1:3000
./target/debug/dytp node -a 127.0.0.1:3001 -g 127.0.0.1:3001
./target/debug/dytp node -a 127.0.0.1:3002 -g 127.0.0.1:3002
```

It means
- `-a`: The node listens on `127.0.0.1:3000`.
- `-g`: The node can be connected on `127.0.0.1:3000` from cloud.

`-g` should be global address as usual. But here we construct the network on local. So the `127.0.0.1:3000` could be looked up from cloud.

If you see `successfully join to the cloud!` message on each terminal, the node was successfully joined to your local cloud.

## Create a request

Now you can send requests by using curl to the gateway.
Try the command. (`127.0.0.1:2888` is the gateway.)

```bash
curl https://example.com -x 127.0.0.1:2888 -L
```

If you get normal response, the network work fine! :+1: