###### ICustomer instance
```c#
var created = ObjectFactory.Create<ICustomer>();
```

###### Customer instance
```c#
// This is obvious
var created = new Customer();
// However ObjectFactory.Create can be used with classes as well
var created = ObjectFactory.Create<Customer>();
// This is generally faster than Activator.CreateInstance<Customer>()
```