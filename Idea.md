# Bouncy

Elastic search in Go

Distributed, replicated, full text search.

Possible stuff...

* Indexing http://blevesearch.com/
* Persistence https://github.com/dgraph-io/badger
* Replica consensus: https://github.com/etcd-io/etcd/tree/master/raft
* P2P comms https://github.com/twitchtv/twirp 
* Consistent Hashing : https://medium.com/@dgryski/consistent-hashing-algorithmic-tradeoffs-ef6b8e2fcae8
   perhaps: code from https://github.com/golang/groupcache
   https://github.com/dgryski/libchash
   https://github.com/dgryski/go-jump)
   https://github.com/buraksezer/consistent
* Perhaps the advantage of using nats.io as the p2p layer offloads some hard problems, initially, and can decide to embed something equivalent for smaller clusters? 

## Design.

* Shard on inbound docs, or at the index file level?
* Rebalancing strategy? 
* Shard count/size for reasonable rebalances vs not too heavy scatter gather searches
* Add a time based shard dimension for optimal time range limits (e.g. log searches)



### Notes
100 shard sweet spot for bleve
http://www.philipotoole.com/increasing-bleve-performance-sharding/bleve-corrected/
