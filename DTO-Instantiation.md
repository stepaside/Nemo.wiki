###### ICustomer instance
     var created = ObjectFactory.Create<ICustomer>();

###### Customer instance
     // This is obvious
     var created = new Customer();
     // However ObjectFactory.Create can be used with classes as well
     var created = ObjectFactory.Create<Customer>();
