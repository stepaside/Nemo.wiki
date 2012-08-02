### Nemo is a
 1. Simple
 2. Fast 
 3. DB agnostic 
 4. [Object](https://github.com/stepaside/Nemo/wiki/Data-Transfer-Objects) mapping library
 5. Where objects can be defined as 
  * [Classes](https://github.com/stepaside/Nemo/wiki/Data-Transfer-Objects#wiki-class)  
  * [Interfaces](https://github.com/stepaside/Nemo/wiki/Data-Transfer-Objects#wiki-interface)
 6. With
  * L1 and L2 [cache support](https://github.com/stepaside/Nemo/wiki/Caching)
  * VERY fast serialization
     * Binary - smallest footprint, 2nd fastest (only to Protocol Buffer) serialization, fastest deserialization
     * XML - fastest XML serialization
     * JSON - fastest JSON serialization/deserialization for object graphs
  * [Transactional](https://github.com/stepaside/Nemo/wiki/Unit-Of-Work) support
  * Immutable [read-only DTO's](https://github.com/stepaside/Nemo/wiki/Read-Only-DTO)
  * Rich [configuration](https://github.com/stepaside/Nemo/wiki/Configuration) options
  * Declarative validation
  * Flexible convention based [data mapping](https://github.com/stepaside/Nemo/wiki/Data-Transfer-Objects#wiki-convention)
  * [Data type conversion](https://github.com/stepaside/Nemo/wiki/Data-Type-Conversion) options (handling enumerations, nullable types, DBNull values, type coercion)
  * [Key generation](https://github.com/stepaside/Nemo/wiki/Key-Generation) options
  * Active Record through extension methods
 7. Targeting .Net 4.0 and higher
 8. Also available as [NuGet package](http://nuget.org/packages/Nemo)