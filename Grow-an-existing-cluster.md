To make an existing cluster larger:

1. Stop the cluster: `./gb stop`
2. Edit the hosts.conf and add entries for the new nodes
2. To install the software on the new nodes: `./gb install`
3. To copy the updated hosts.conf to the existing cluster members: `./gb installconf`
4. Start the cluster: `./gb start`
5. Rebalance the cluster: Click the "rebalance shards" button on the "master controls" page