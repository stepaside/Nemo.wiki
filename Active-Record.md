Here is the step-by-step example of Active Record Pattern implementation with Nemo. Although all CUD methods are not part of the objects they are available as extension methods and assume a match between an entity and a data row.

### Step 1: Configure Nemo

```c#
ConfigurationFactory.Configure()
                .SetGenerateDeleteSql(true)
                .SetGenerateUpdateSql(true)
                .SetGenerateInsertSql(true);
```

### Step 2: Define Entities

```c#
[Table("Customers")]
public class Customer : IBusinessObject
{
     [MapColumn("CustomerID"), PrimaryKey]
     public string Id { get; set; }
     [MapColumn("CustomerName")]
     public string Name { get; set; }
     public List<Order> Orders get; set; }
}

[Table("Orders")]
public class Order : IBusinessObject
{
     [MapColumn("OrderID"), PrimaryKey]
     public int Id { get; set; }
     [MapColumn("CustomerID"), References(typeof(Customer))]
     public string CustomerId { get; set; }
     public string ShipPostalCode { get; set; }
}
```

### Step 3: Retrieve Objects

```c#
var customer = ObjectFactory.Retrieve<Customer, Order>(
                                     sql: @"select * from Customers where CustomerID = @CustomerID; 
                                            select * from Orders where CustomerID = @CustomerID",
                                     parameters: new ParamList { CustomerId => "ALFKI" },
                                     mode: FetchMode.Eager).First();
```

### Step 4: Modify Objects

```c#
customer.Delete() // Delete a customer

/* OR */

customer.Name += " Inc.";
customer.Update(); // Update a customer

/* OR */

// Unit of work allows to track an instance and apply updates in batch
using (ObjectScope.New(customer, autoCommit: false))
{
     customer.Name += " Inc.";
     customer.Orders[0].ShipPostalCode = "11111";
     customer.Orders.RemoveAt(1);

     var o = ObjectFactory.Create<IOrder>();
     o.CustomerId = customer.Id;
     o.ShipPostalCode = "22222";
     customer.Orders.Add(o);

     // Access previous state of the customer
     Assert.AreNotEqual(customer.Old().Name, customer.Name);

     //customer.Rollback();
     customer.Commit();
}
```