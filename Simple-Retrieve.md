### Overview
 * Maps ADO.NET results to specified DTO's
 * Executes direct SQL statements when a **_sql_** parameter is passed
 * Otherwise executes a stored procedure based on the configurable naming convention and optional **_operation_** parameter value

### Simple retrieve with dynamic parameters
Dynamic parameters are defined as a list of lambda expressions.
```c#
// By default executes Customer_Retrieve stored procedure
var retrieve_customer_dyn = ObjectFactory.Retrieve<Customer>(parameters: new ParamList { CustomerID => "ALFKI" });
```

### Simple retrieve with actual parameters
```c#
// By default executes Customer_Retrieve stored procedure
var retrieve_customer = ObjectFactory.Retrieve<Customer>(parameters: new[] { new Param { Name = "CustomerID", 
                                                                                         Value = "ALFKI" } });
```
### Simple retrieve with dynamic parameters and custom operation name
```c#
// By default executes Customer_RetrieveByCountry stored procedure
var retrieve_customers_by_country = ObjectFactory.Retrieve<Customer>(operation: "RetrieveByCountry", 
                                                             parameters: new ParamList { Country => "USA" });
```

### Simple retrieve with parameterized sql query instead of an operation name
```c#
var retrieve_customer_sql = ObjectFactory.Retrieve<Customer>(
                                               sql: "select * from Customers where CustomerID = @CustomerID", 
                                               parameters: new ParamList { CustomerID => "ALFKI" });
```

**Click [here](https://github.com/stepaside/Nemo/wiki/Advanced-Retrieve) for advanced retrieve features.**