Sometimes a developer is posed with a problem of data type mismatch between a .NET type and ADO.NET supported types (or even underlying column type). For example, a column which contains NULL will not map easily to an `int` property. That's why Nemo provides various data conversion attributes a developer can declare on a  property of a DTO in order to make mapping smoother.

```c#
public interface IOrder : IBusinessOrder
{
    int OrderId { get; set; }
    ...
    [TypeConverter(typeof(DBNullableTypeConverter<DateTime>))]
    DateTime? ShippingDate { get; set; }
}
```

DBNull mapping to strings is handled similarly:

```c#
public interface ICustomer : IBusinessOrder
{
    string CustomerId { get; set; }
    ...
    [TypeConverter(typeof(DBNullableStringConverter))]
    string CompanyName { get; set; }
}
```

It is also easy to convert comma-delimited text values into a list:

```c#
public interface ICustomer : IBusinessOrder
{
    string CustomerId { get; set; }
    ...
    [TypeConverter(typeof(ListConverter<int>))]
    List<int> string OrderIdList { get; set; }
}
```