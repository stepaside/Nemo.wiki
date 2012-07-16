All data transfer objects must implement `IBusinessObject` marker interface.

###### [As interface](#interface)
```c#
public interface ICustomer : IBusinessObject
{
     [PrimaryKey, MapColumn("CustomerID")]
     string Id { get; set; }
     string CompanyName { get; set; }
     IList<IOrder> Orders { get; set; }
}
```

###### [As class](#class)
```c#
public class Customer : IBusinessObject
{
     [PrimaryKey, MapColumn("CustomerID")]
     public string Id { get; set; }
     public string CompanyName { get; set; }
     public IList<IOrder> Orders { get; set; }
}   
```
