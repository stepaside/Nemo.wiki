L1 cache is a "session" based, short lived, non persistent and not shared cache.
It is also referred to as "buffering" or context level cache within Nemo. 
The content lives in the memory of the executing thread; however some setup is required for ASP.NET applications.
Although L1 cache type can be configured globally, it can also be enabled/disabled for a specific region of code using `CacheScope` class.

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
using (new CacheScope(buffered: buffered, cacheType: CacheType.Memcached))
{
    // Your code here
}
```

