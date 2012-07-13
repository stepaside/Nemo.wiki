Configuration must initialized on application start-up. In case it is not, default configuration values will be assumed. Configuration values cannot be modified during run-time.
<!-- language: lang-cpp --> 
     ObjectFactory.Configure()
          // default L2 cache lifetime
          .SetCacheLifeTime(3600)
          
          // specify default changed tracking mode used by unit-of-work implementation
          // ChangeTrackingMode.Automatic - detect changes automatically and produce merge script
          // ChangeTrackingMode.Manual - developer is responsible for committing his/her own changes
          // ChangeTrackingMode.Debug - same as Automatic except the merge script is not applied 
          //                            to the underlying storage, but sent to the output window
          .SetDefaultChangeTrackingMode(ChangeTrackingMode.Debug) 
          
          // specify default fetch mode used by retrieve implementation
          // FetchMode.Lazy - use DataReader to retrieve ADO.NET results
          // FetchMode.Eager - use DataTable (or DataSet) to retrieve ADO.NET results
          .SetDefaultFetchMode(FetchMode.Lazy)

          // specify default materialization mode used by retrieve implementation
          // MaterializationMode.Partial - is a version tolerant materialization lenient towards DTO modifications
          // Materialization.Exact - is a strict, not version tolerant materialization
          .SetDefaultMaterializationMode(MaterializationMode.Partial)

          // specifies default L1 cache implementation
          // ContextLevelCacheType.LazyList - cache as much data as necessary
          // ContextLevelCacheType.List - cache all data returned
          // ContextLevelCacheType.None - turn off L1 cache by default
          .SetContextLevelCache(ContextLevelCacheType.LazyList)

          // specifies stored procedure naming convention
          .SetDefaultOperationNamingConvention(OperationNamingConvention.PrefixTypeName_Operation)
          
          // specifies standard stored procedure prefix;
          // given the naming convention from above, suppose a developer calls ObjectFactory.Retrieve for ICustomer
          // passing operation "RetrieveByCountry"; 
          // in this case it will execute spDTO_Customer_RetrieveByCountry stored procedure
          .SetOperationPrefix("spDTO_")

          // specifies default hash algorithm used to compute a hash code for a DTO
          .SetDefaultHashAlgorithm(HashAlgorithmName.Jenkins)

          // specifies whether to enable distributed locking for distributed cache implementation;
          // distributed locking in this context helps to alleviate thundering herd effect
          .ToggleDistributedLocking(false)

          // this is quite self-explanatory
          .ToggleLogging(false)

          // specifies whether to enable cache collision detection;
          // collision detection works only if two (or more) DTO's of different types produce the same hash code
          .ToggleCacheCollisionDetection(false)

          // specifies whether to enable distributed lock verification;
          // distributed lock verification maybe necessary only in a web-farm environment;
          // it is unnecessary in any single server environment
          .ToggleDistributedLockVerification(false);