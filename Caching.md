L1 cache is a "session" based, short lived, non persistent and not shared cache.
It is also referred to as "buffering" or context level cache within Nemo. 
The content lives in the memory of the executing thread; however some setup is required for ASP.NET applications.
Although L1 cache type can be configured globally, it can also be enabled/disabled for a specific region of code using `CacheScope` class.

```c#
// Turn off "buffering" even if it is enabled by default
using (new CacheScope(buffered: false))
{
    ObjectFactory.Retrieve<ICustomer>(parameters: new ParamList { CustomerID => "ALFKI" });
    // The following repeated call will go to either database or underlying L2 cache
    ObjectFactory.Retrieve<ICustomer>(parameters: new ParamList { CustomerID => "ALFKI" });
}
```

L2 is a shared cache; the implementation is provided by the external cache provider. The content can be controlled through various mechanisms: expiration policies, cache dependencies and cache API's. L2 cache comes in various flavors:

<table>
<thead>
<tr>
<td>Cache Type</td>
<th>Memcached</th>
<th>Couchbase</th>
<th>Redis</th>
<th>Local Cache</th>
<th>Replicated Local Cache</th>
<th>Disk</th>
</tr>
<tr>
<td><b>Out Of Process</b></td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>Yes</td>
</tr>
<tr>
<td><b>Distributed</b></td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr>
<td><b>Fault Tolerant</b></td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>No</td>
</tr>
<tr>
<td><b>Persistent</b></td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>Yes</td>
</tr>
</table>

A developer can enforce L2 cache by means of declaring Cache attribute on a DTO as well as by utilizing `CacheScope` class.

```c#
// Cache all instances of ICustomer in a local cache
[Cache(Type = CacheType.Local)]
public interface ICustomer : IBusinessObject
{
    [PrimaryKey, MapColumn("CustomerID")]
    string Id { get; set; }
    string CompanyName { get; set; }
    IList<IOrder> Orders { get; set; }
}
```

```c#
// Set cache type to be Memcached 
// CacheScope always overrides cache setting defined by Cache attribute
using (new CacheScope(cacheType: CacheType.Memcached))
{
    // For the following execution ICustomer instance will be cached using Memcached cache provider
    ObjectFactory.Retrieve<ICustomer>(parameters: new ParamList { CustomerID => "ALFKI" });
}
// Upon exiting cache scope, all cache items that were created during cache scope lifetime will be automatically cleaned up
```

