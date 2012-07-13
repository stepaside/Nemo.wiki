###### Overview
 * Maps ADO.NET results to specified DTO's
 * Executes direct SQL statements passed as _sql_ parameter
 * Otherwise executes a stored procedure based on the configurable naming convention 

###### Simple retrieve with dynamic parameters
     // By default executes Customer_Retrieve stored procedure
     var retieve_customer_dyn = ObjectFactory.Retrieve<ICustomer>(parameters: new ParamList { CustomerID => "ALFKI" });

###### Simple retrieve with actual parameters
     // By default executes Customer_Retrieve stored procedure
     var retieve_customer = ObjectFactory.Retrieve<ICustomer>(parameters: new[] { new Param { Name = "CustomerID", 
                                                                                              Value = "ALFKI" } });

###### Simple retrieve with dynamic parameters and custom operation name
     // By default executes Customer_RetrieveByCountry stored procedure
     var retieve_customers_by_country = ObjectFactory.Retrieve<ICustomer>(operation: "RetrieveByCountry", 
                                                                         parameters: new ParamList { Country => "USA" });

###### Simple retrieve with sql statement operation
      var retieve_customer_sql = ObjectFactory.Retrieve<ICustomer>(
                                                   sql: "select * from Customers where CustomerID = @CustomerID", 
                                                   parameters: new ParamList { CustomerID => "ALFKI" });