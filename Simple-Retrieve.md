###### Overview
 * Retrieve can accept direct SQL statement by means of _sql_ parameter

###### Simple retrieve with dynamic parameters
     var retieve_customer_dyn = ObjectFactory.Retrieve<ICustomer>(parameters: new ParamList { CustomerID => "ALFKI" });