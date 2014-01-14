L1 cache is a "session" based, short lived, non persistent and not shared cache.
It is also referred to as "buffering" or context level cache within Nemo. 
The content lives in the memory of the executing thread; however some setup is required for ASP.NET applications.

```c#
// HttpApplication.PostAuthenticateRequest event handler
protected void Application_OnPostAuthenticateRequest(object sender, EventArgs e)
{
    Thread.CurrentPrincipal = new ThreadedPrincipal(Thread.CurrentPrincipal) 
    HttpContext.Current.User = new ThreadedPrincipal(HttpContext.Current.User) 
}
```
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
<tr>
<td rowspan="2" valign="bottom" align="center"><b><i>Features</i></b></td>
<td colspan="5" align="center"><b><i>Cache Types</i></b></td>
</tr>
<tr>
<td><b>Memcached</b></td>
<td><b>Couchbase</b></td>
<td><b>Redis</b></td>
<td><b>Memory</b></td>
<td><b>Disk</b></td>
</tr>
<tr>
<td><b>Out Of Process</b></td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
</tr>
<tr>
<td><b>Distributed</b></td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
</tr>
<tr>
<td><b>Fault Tolerant</b></td>
<td>No</td>
<td>Yes</td>
<td>Yes*</td>
<td>No</td>
<td>No</td>
</tr>
<tr>
<td><b>Persistent</b></td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
</tr>
</table>

A developer can configure L2 cache by defining Cache attribute on a DTO as well as by utilizing `CacheScope` class.

###### Setup cache using Cache attribute
```c#
// Cache all instances of ICustomer in a local cache
[Cache(Type = typeof(MemoryCacheProvider))]
public interface ICustomer : IBusinessObject
{
    [PrimaryKey, MapColumn("CustomerID")]
    string Id { get; set; }
    string CompanyName { get; set; }
    IList<IOrder> Orders { get; set; }
}
```

###### Externalizing caching options
```c#
// Cache all instances of ICustomer 
// based on CustomerCache key inside .config file
[Cache(ConfigurationKey= "CustomerCache")]
public interface ICustomer : IBusinessObject
{
    [PrimaryKey, MapColumn("CustomerID")]
    string Id { get; set; }
    string CompanyName { get; set; }
    IList<IOrder> Orders { get; set; }
}
```

###### Setup cache using `CacheScope`
```c#
// Set cache type to be Memcached 
// CacheScope always overrides cache setting defined by Cache attribute
using (new CacheScope(cacheType: typeof(MemcachedCacheProvider))
{
    // For the following execution ICustomer instance will be cached using Memcached cache provider
    ObjectFactory.Retrieve<ICustomer>(parameters: new ParamList { CustomerID => "ALFKI" });
}
// Upon exiting cache scope, all cache items that were created during cache scope lifetime will be automatically cleared
```

###### Setup cache dependencies
Currently Delete and Update methods will automatically purge/invalidate cache if the operation is successful. For example,

```c#
var customer = ObjectFactory.Retrieve<ICustomer>(new ParamList { { CustomerId => "ALFKI" } }).First();
customer.Update() // Invalidates cache for customer
// The following call hits the database
customer = ObjectFactory.Retrieve<ICustomer>(new ParamList { { CustomerId => "ALFKI" } }).First();
```

Insert, however, is a bit more challenging. If one wants to invalidate objects which are not part of the object graph then we can't simply guess what those objects are. We also can't invlidate freshly created object simply because it hasn't participated in any queries yet. This is where cache dependencies come into play. Let's add a dependency to the definition of `ICustomer`.

```c#
[Cache(Type = typeof(MemoryCacheProvider))]
[QueryDependency("CompanyName")]
public interface ICustomer : IBusinessObject
{
    [PrimaryKey, MapColumn("CustomerID")]
    string Id { get; set; }
    string CompanyName { get; set; }
    IList<IOrder> Orders { get; set; }
}
```

Once a new customer is added, all queries which were executed using CompanyName parameter which value equals to the CompanyName property of the inserted object will be invalidated. 

One can also use more than one query dependency. Here is an example: a user is assigned a license which gives him/her an access to a particular product/application

```c#
[Cache(Type = typeof(MemoryCacheProvider))]
[QueryDependency("UserId"), QueryDependency("ApplicationId")]
public class License : IBusinessObject
{
    [PrimaryKey(Position = 0)]
    public int UserId { get; set; }
    [PrimaryKey(Position = 1)]
    public int ApplicationId { get; set; }
}
```

In this case we set dependencies to invalidate all licenses that were retrieved using either a supplied user id or application id.

**Note:** Use of `QueryDependency` is optional since Nemo tries to use more aggressive invalidation in case no dependency is specified. If this is the case, Nemo will generate query dependencies based on the simple properties of the inserted object. As it was mentioned, this may invalidate more queries than needed.