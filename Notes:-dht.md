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

* __(high) Beam search consistency:__ beam search writer must continue until k nodes _accept_ store. Otherwise it is vulnerable to attack (3). Beam search reader should only give up if it finds k nearest nodes that accepted request and returned no value, i.e. non-responding nodes do not 


### (medium) Bulk RPC operations
We may or may not want to implement group rpc operations to avoid unnecessary round-trips:
  * __find node + cache value(s)__ for beam search writer to cache results along the way (use fixed-size lru cache?)
  * __bulk store__ for batch beam search writer to store multiple values
  * __find value(s)__ for batch beam search reader

### (medium) Cache refresh
If we have used a cached value (either locally or someone called get_value) and this value is about to expire, launch a background beam search to update cache; the request itself should have reduced priority. This will remove latency spikes when frequent values are falling out of cache. Optional: do this only for top-k most frequently used values, make the decision t seconds before expiration.

### (low) Beam-search give-up timer:
If a beam search coroutine awaits response for more than n seconds (n < timeout), it should start new request right away in a separate coroutine, but still await response for full timeout. To ensure convergence, choose n so that >50% requests that didn't respond in n seconds never respond.




### traverse_dht for multiple concurrent queries
-----------------------------------------------
```python
import asyncio
import heapq
from typing import Dict, Awaitable, Callable, Any, Optional, Tuple, List, Set, Collection

DHTID, DHTValue, DHTExpiration, Endpoint = int, Any, float, Tuple[str, int]
DHTID_Key = DHTID_Peer = DHTID
NEG_XOR_DISTANCE = XOR_DISTANCE = int
MinHeap, ROOT = List, 0

xor_distance = lambda x, y : int(x ^ y)

class RPC:
    ping: Callable[[DHTID_Peer], Awaitable[DHTID_Peer]]
    store: Callable[[DHTID_Peer, Dict[DHTID_Key, Tuple[DHTValue, DHTExpiration]]], Awaitable[List[bool]]]
    query: Callable[[DHTID_Peer, Dict[DHTID_Key, DHTExpiration]],
                     Awaitable[Dict[DHTID_Key, Tuple[Optional[DHTValue], Optional[DHTExpiration], List[DHTID_Peer]]]]]


async def traverse_dht(
        data: Dict[DHTID_Key, Tuple[DHTValue, DHTExpiration]], initial_peers: List[DHTID_Peer],
        beam_size: int,
        get_neighbors: Callable[[DHTID_Peer, Dict[DHTID_Key, DHTExpiration]],
                                Awaitable[Dict[DHTID_Key, List[DHTID_Peer], bool]]],
        #                                                 ^-nearest peers-^  ^--should_stop_this_key
        found_callback: Callable[[DHTID_Key, List[DHTID_Peer], Set[DHTID_Peer]], Awaitable[Any]]):
        #                                           ^---nearest---^  ^---visited---^
    visited_nodes: Set[DHTID_Peer] = set()
    known_nodes: Dict[DHTID_Key, Dict[DHTID_Peer, XOR_DISTANCE]] = {}
    candidate_nodes: Dict[DHTID_Key, MinHeap[Tuple[XOR_DISTANCE, DHTID_Peer]]] = {}
    nearest_nodes: Dict[DHTID_Key, MinHeap[Tuple[NEG_XOR_DISTANCE, DHTID_Peer]]] = {}
    upper_bound = lambda key: -nearest_nodes[key][ROOT][0] if len(nearest_nodes[key]) >= beam_size else float('inf')
    VALUE, EXPIRATION = 0, 1

    pending_tasks: Set[Awaitable] = set()

    for key in data:
        known_nodes[key] = {peer: xor_distance(peer, key) for peer in initial_peers}
        candidate_nodes[key] = [(xor_distance(peer, key), peer) for peer in initial_peers]
        heapq.heapify(candidate_nodes[key])
        nearest_nodes[key] = [(-xor_distance(peer, key), peer) for peer in initial_peers]
        heapq.heapify(nearest_nodes[key])

    while candidate_nodes:
        # 1. pick a node to expand
        chosen_key: DHTID_Key = min(candidate_nodes.keys(), key=lambda key: candidate_nodes[key][ROOT])
        chosen_peer, chosen_distance_to_key = heapq.heappop(candidate_nodes[chosen_key])
        if chosen_peer in visited_nodes: continue

        if chosen_distance_to_key >= upper_bound(chosen_key):
            del candidate_nodes[chosen_key], known_nodes[chosen_key]
            pending_tasks.add(asyncio.create_task(found_callback(
                chosen_key, [peer for _, peer in heapq.nlargest(beam_size, nearest_nodes[chosen_key])], visited_nodes)))
            continue # we no longer need to search for this guy, choose another candidate
        del chosen_distance_to_key

        # 2. find his neighbors
        response = await get_neighbors(
            chosen_peer, {remaining_key: data[remaining_key][EXPIRATION] for remaining_key in candidate_nodes.keys()})
        visited_nodes.add(chosen_peer)

        for key, (nearest_neighbors, key_finished) in response.items():
            if key_finished:
                del candidate_nodes[chosen_key], known_nodes[chosen_key]
                pending_tasks.add(asyncio.create_task(found_callback(
                    key, [peer for _, peer in heapq.nlargest(beam_size, nearest_nodes[key])], visited_nodes)))
                continue  # we finished search for this key, no need to expand further

            for neighbor in nearest_neighbors:
                if neighbor in visited_nodes: continue
                distance = xor_distance(neighbor, key)
                #                                     v------ this is redundant based on the definition of upper_bound
                if distance <= upper_bound(key) or len(nearest_nodes[key]) < beam_size:
                    heapq.heappush(candidate_nodes[key], (distance, neighbor))

                    heapq_add_or_replace = heapq.heappush if len(nearest_nodes[key]) < beam_size else heapq.heappushpop
                    heapq_add_or_replace(nearest_nodes[key], (-distance, neighbor))

    await asyncio.wait(pending_tasks) # wait for all callbacks to finish
    return {key: [peer for _, peer in heapq.nlargest(beam_size, nearest_nodes[key])] for key in data}, visited_nodes




```