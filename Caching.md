L1 cache is a "session" based, short lived, non persistent and not shared cache.
It is also referred to as "buffering" or context level cache within Nemo. 
The content lives in the memory of the executing thread; however some setup is required for ASP.NET applications.
Although L1 cache type can be configured globally, it can also be enabled/disabled for a specific region of code using `CacheScope` class.

L2 is a shared cache; the implementation is provided by the external cache provider. The content can be controlled through various mechanisms: expiration policies, cache dependencies and cache API's. L2 cache comes in various flavors:
* Memcached (out of process, distributed, fault tolerant)
* Couchbase (out of process, distributed, persistent, fault tolerant)
* Redis (out of process, distributed, persistent, fault tolerant)
* Local cache (in-process, non-distributed, non-persistent)
* Replicated local cache (in-process, distributed, non-persistent)
* Disk (out of process, non-distributed, persistent)

A developer can enforce L2 cache by means of declaring Cache attribute on a DTO as well as by utilizing `CacheScope` class.


