L1 cache is a "session" based, short lived, non persistent and not shared cache.
It is also referred to as "buffering" or context level cache within Nemo.

L2 is a shared cache; the implementation is provided by the external cache provider. The content can be controlled through various mechanisms: expiration policies, cache dependencies and cache API's. A developer can enforce L2 cache by means of declaring Cache attribute on a DTO as well as by utilizing `CacheScope` class.


