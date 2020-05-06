### (medium/high) DDOS protection
As of right now, each dht node runs an event loop that processes incoming requests as they appear. This unveils a number of vulnerabilities

(1) if a lot of nodes suddenly want a piece of a particular node, it will no longer be able to process incoming requests and may lose its peers (a dht node removes a peer from table if this peer doesn't respond to a request)
(2) an attacker can create a lot of dht clients and ping one given dht node to death
(3) if an attacker wants so block a particular value in the dht, it can find k nearest neighbors and actively ddos it with requests. Hence no one will be able to store or get this value


To mitigate those issues, we may want to enforce priorities:
* __(medium) Peers first:__ a dht node will respond to request from peers before any requests from non-peers and in turn before any request from clients - to avoid losing routing information, to protect from (2)
* __(medium) RPC order:__ peers: ping > find_value > find_node > store, others: find_value > find_node > store > ping
   * why ping first: if we do not respond to peers' ping, they will exclude us from their routing tables.
   * also {maybe} exclude peers for too many incoming requests?
   * incoming requests > outgoing requests?

* __(high) Beam search consistency:__ beam search writer must continue until k nodes _accept_ store. Otherwise it is vulnerable to attack (3). Beam search reader should only give up if it finds k nearest nodes that accepted request and returned no value, i.e. non-responding nodes do not count 

### (medium) Bulk RPC operations
We may or may not want to implement group rpc operations to avoid unnecessary round-trips:
  * __find node + cache value(s)__ for beam search writer to cache results along the way (use fixed-size lru cache?)
  * __bulk store__ for batch beam search writer to store multiple values
  * __find value(s)__ for batch beam search reader

### (medium) Cache refresh
If we have used a cached value (either locally or someone called get_value) and this value is about to expire, launch a background beam search to update cache; the request itself should have reduced priority. This will remove latency spikes when frequent values are falling out of cache. Optional: do this only for top-k most frequently used values, make the decision t seconds before expiration.

### (low) Beam-search give-up timer:
If a beam search coroutine awaits response for more than n seconds (n < timeout), it should start new request right away in a separate coroutine, but still await response for full timeout. To ensure convergence, choose n so that >50% requests that didn't respond in n seconds never respond.