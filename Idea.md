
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


## Design.

* Rebalancing strategy? 
* Shard count/size for reasonable rebalances vs not too heavy scatter gather searches
* Add a time based shard dimension for optimal time range limits (e.g. log searches)



### Notes
100 shard sweet spot for bleve
http://www.philipotoole.com/increasing-bleve-performance-sharding/bleve-corrected/


### Bleve

Two index types:
* upside_down
* scorch

registered with ...

`registry.RegisterIndexType(Name, NewUpsideDownCouch)`

this is the name=>constructor pair

called from `init()` functions within `bleve/index/*` (not `store` sub package)
example constructor...

```
func NewUpsideDownCouch(storeName string, storeConfig map[string]interface{}, analysisQueue *index.AnalysisQueue) (index.Index, error) {
	rv := &UpsideDownCouch{
		version:       Version,
		fieldCache:    index.NewFieldCache(),
		storeName:     storeName,
		storeConfig:   storeConfig,
		analysisQueue: analysisQueue,
	}
	rv.stats = &indexStat{i: rv}
	return rv, nil
}
```

all this is called from `index_impl.go`

where the constructor is then called...
`rv.i, err = indexTypeConstructor(rv.meta.Storage, kvconfig, Config.analysisQueue)`


Two storages:
* boltdb - bolt DB
* gtreap - in memory balanced-binary trea

Registered with...

`func RegisterKVStore(name string, constructor KVStoreConstructor) {`

called from `init()` in `bleve/index/store`



mapping
-------

`func NewIndexMapping() *IndexMappingImpl {`

from 

`bleve/mapping/index.go`

and then `MapDocument(doc *document.Document, data interface{}) error {`
is called on it.


```
type BackIndexStoreEntry struct {
	Field            *uint32  `protobuf:"varint,1,req,name=field" json:"field,omitempty"`
	ArrayPositions   []uint64 `protobuf:"varint,2,rep,name=arrayPositions" json:"arrayPositions,omitempty"`
	XXX_unrecognized []byte   `json:"-"`
}

type BackIndexTermsEntry struct {
	Field            *uint32  `protobuf:"varint,1,req,name=field" json:"field,omitempty"`
	Terms            []string `protobuf:"bytes,2,rep,name=terms" json:"terms,omitempty"`
	XXX_unrecognized []byte   `json:"-"`
}
```