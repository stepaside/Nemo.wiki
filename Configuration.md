Configuration must be initialized on application start-up. In case it is not, default configuration values will be assumed. Configuration values cannot be modified during run-time.
```c#
ObjectFactory.Configure()
     // default L2 cache lifetime in seconds
     .SetDefaultCacheLifeTime(3600)

     // specifies default connection name from connectionStrings configuration section
     .SetDefaultConnectionName("DbConnection")
          
     // specifies default change tracking mode used by unit-of-work implementation
     // ChangeTrackingMode.Automatic - detect changes automatically and produce merge script
     // ChangeTrackingMode.Manual - developer is responsible for committing his/her own changes;
     //                  unit-of-work implementation provides object level commit/rollback functionality
     //                  with implicit transaction
     // ChangeTrackingMode.Debug - same as Automatic except the merge script is not applied 
     //                            to the underlying storage, but sent to the output window
     .SetDefaultChangeTrackingMode(ChangeTrackingMode.Debug) 
          
     // specifies default fetch mode used by retrieve implementation
     // FetchMode.Lazy - use DataReader to retrieve ADO.NET results
     // FetchMode.Eager - use DataTable (or DataSet) to retrieve ADO.NET results
     .SetDefaultFetchMode(FetchMode.Lazy)

     // specifies default materialization mode used by retrieve implementation
     // MaterializationMode.Partial - is a version tolerant materialization using dynamic proxy
     // Materialization.Exact - is a strict, not version tolerant materialization using dynamic method for mapping
     .SetDefaultMaterializationMode(MaterializationMode.Partial)

     // specifies default L1 cache implementation
     // ContextLevelCacheType.LazyList - cache as much data as necessary
     // ContextLevelCacheType.List - cache all data returned
     // ContextLevelCacheType.None - turn off L1 cache by default
     .SetDefaultContextLevelCache(ContextLevelCacheType.LazyList)

     // specifies stored procedure naming convention
     .SetDefaultOperationNamingConvention(OperationNamingConvention.PrefixTypeName_Operation)
          
     // specifies standard stored procedure prefix;
     // suppose a developer calls ObjectFactory.Retrieve for ICustomer 
     // with operation value "RetrieveByCountry"; given the naming convention from above,  
     // Retrieve will execute spDTO_Customer_RetrieveByCountry stored procedure
     .SetOperationPrefix("spDTO_")

     // specifies default hash algorithm used to compute a hash code for a DTO;
     // hash code is used primarily for object caching as well as for DTO equality comparer implementation
     .SetDefaultHashAlgorithm(HashAlgorithmName.Jenkins)

     // specifies secret key to be used with HMAC hash algorithms
     .SetSecretKey("secret")

     // this is self-explanatory
     .SetLogging(false)

     // specifies whether to enable cache collision detection;
     // collision detection works only if two (or more) DTO's of different types produce the same hash code
     .SetCacheCollisionDetection(false)

     // specifies default distributed lock timeout in seconds;
     // distributed lock is applied in cache contention mitigation purposes
     .SetDistributedLockTimeout(60)

     // specifies default stale cache timeout in minutes
     .SetStaleCacheTimeout(2)

     // specifies default serialization mode used by Nemo binary serializer
     // SerializationMode.Compact               - serialized data does not include property names; 
     //                                           inclusion of the property names provides version tolerant 
     //                                           deserialization, thus this mode does not guarantee any
     //                                           version compatibility;
     //                                           by selecting this mode the resulting binary footprint 
     //                                           becomes smaller and property data is written in the 
     //                                           order it appears in the class/interface declaration; 
     //                                           properties marked with DoNotSerialize attribute are 
     //                                           skipped
     // SerializationMode.SerializeAll          - ignore DoNotSerialize  attribute during serialization
     // SerializationMode.IncludePropertyNames  - include property names in serialized data; this mode 
     //                                           provides version tolerant deserialization given that 
     //                                           properties are added to the class/interface declaration
     .SetDefaultSerializationMode(SerializationMode.Compact)

     // specifies whether to enable delete statement generation vs. resorting to 
     // a naming convention based stored procedure; this works only with Delete() extension method;
     .SetGenerateDeleteSql(false)

     // specifies whether to enable insert statement generation vs. resorting to 
     // a naming convention based stored procedure; this works only with Insert() extension method;
     .SetGenerateInsertSql(false)

     // specifies whether to enable update statement generation vs. resorting to 
     // a naming convention based stored procedure; this works only with Update() extension method;
     .SetGenerateUpdateSql(false)

     // specifies default L2 cache provider
     .SetDefaultCacheProvider(typeof(MemcachedCacheProvider)

     // specifies default persistent cache provider used to keep track of all the cached query keys;
     // the provider must implement IPersistentCacheProvider interface;
     // this is used for invalidation of cache dependencies
     .SetTrackingCacheProvider(typeof(RedisCacheProvider))

     // specifies default value to indicate whether cache dependency invalidatation uses versioned queries vs. tracked queries
     // this approach is an alternative to the query tracking
     .SetQueryInvalidationByVersion(false);
```