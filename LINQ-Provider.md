Nemo implements IQueryable<> with limited support LINQ support: `where`, `order by` as well as Skip and Take extension methods (for pagination). The implementation is considered experimental and is under current development.

The purpose of the `NemoQueryable<>` was to introduce `IQueryable<>` equivalent for `ObjectFactory.Select<>` method.

**Note:** grouping, joins, aggregate functions, custom projections as well as ordering by anything other than column name are not currently supported.

```c#
var query = from c in new NemoQueryable<Customer>()
            where c.Country == "USA"
            order by c.CustomerID descending
            select c;
var customers = query.Skip(10).Take(20);

// Executes the query here
foreach(var customer in customers)
{
  // Do something here
} 
```