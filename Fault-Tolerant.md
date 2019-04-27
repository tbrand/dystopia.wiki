This page describes the Dystopia's behaviors when each component is down.

## When gateway is down
Users who use the gateway can't execute any requests. No effects for other users.

## When node is down
The node will be removed from cloud right after checking its health. The routes contains the die nodes will be failed. The interval of healthcheck is decide by cloud manager.

## When cloud is down
Gateway would be failed to sync node list on cloud. But if the nodes on the route alive, requests would be succeeded. There is no effects on nodes except it doesn't receive healthcheck requests from cloud.