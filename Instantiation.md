###### ICustomer instance
     var created = ObjectFactory.Create<ICustomer>();

###### Customer instance
     var created = new Customer();
     // ObjectFactory.Create can be used with both classes and interfaces
     // var created = ObjectFactory.Create<Customer>();
