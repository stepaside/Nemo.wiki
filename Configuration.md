Configuration must be initialized on application start-up. In case it is not, default configuration values will be assumed. Configuration values cannot be modified during run-time.
```c#
ObjectFactory.Configure()
     // default L2 cache lifetime in seconds
     .SetCacheLifeTime(3600)
          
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
     .SetContextLevelCache(ContextLevelCacheType.LazyList)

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

     // this is self-explanatory
     .ToggleLogging(false)

     // specifies whether to enable cache collision detection;
     // collision detection works only if two (or more) DTO's of different types produce the same hash code
     .ToggleCacheCollisionDetection(false)

     // specifies whether to enable distributed lock verification;
     // distributed lock verification may be necessary only in a web-farm environment;
     // it is unnecessary in any single server environment
     .ToggleDistributedLockVerification(false)

     // specifies how Nemo should mitigate distributed cache contention (thundering herd problem)
     // CacheContentionMitigationType.None - do nothing, let contention resolve on its own
     //
     // CacheContentionMitigationType.DistributedLocking - use distributed locks to resolve contention; 
     //                                                    this would make sure that only one client within 
     //                                                    the web farm will be able to populate missing cache      
     //                                                    item while other clients will wait until cache item 
     //                                                    becomes available
     //
     // CacheContentionMitigationType.UseStaleCache - if this option is used, every item is cached as a 
     //                                               TemporalValue adapter instance which encapsulates the original 
     //                                               item plus the actual expiration time; 
     //                                               an adapter expiration time is actually extended by a 
     //                                               configurable value (which is at least 1 minute, and 2 
     //                                               minutes by default);
     //                                               this option ensures that while only one process updates 
     //                                               the cache item, others will not wait for it but instead       
     //                                               use stale version of the cache
     .SetCacheContentionMitigation(CacheContentionMitigationType.None)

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
     .ToggleGenerateDeleteSql(false)

     // specifies whether to enable insert statement generation vs. resorting to 
     // a naming convention based stored procedure; this works only with Insert() extension method;
     .ToggleGenerateInsertSql(false)

     // specifies whether to enable update statement generation vs. resorting to 
     // a naming convention based stored procedure; this works only with Update() extension method;
     .ToggleGenerateUpdateSql(false);
```