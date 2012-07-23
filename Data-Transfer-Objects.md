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

Using `ObjectFactory` a developer can 
 * [Instantiate](https://github.com/stepaside/Nemo/wiki/DTO-Instantiation) a DTO
 * [Map](https://github.com/stepaside/Nemo/wiki/DTO-Binding-and-Mapping) DTO from any other (e.g., legacy) object
 * [Bind](https://github.com/stepaside/Nemo/wiki/DTO-Binding-and-Mapping) a DTO defined as interface to a any (e.g., legacy) object
 * [Retrieve](https://github.com/stepaside/Nemo/wiki/Simple-Retrieve) a DTO (or a list of DTO's) from an underlying storage
 * Perform CUD operations (**Note:** CUD operations are based on stored procedures with enforced naming convention; one cannot specify SQL statement as a parameter to a CUD method)