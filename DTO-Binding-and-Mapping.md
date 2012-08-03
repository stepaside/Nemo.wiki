### Bind vs. Map
 * Bind works only with interfaces 
 * Bind generates a dynamic proxy adapter which wraps an original instance thus forcing the same declaration (get/set) as matched properties (if property in the adapted class is declared as read-only, it has to be declared as read-only in the target interface as well)
 * Map creates an instance an then generates a dynamic method to facilitate copying of data for matched properties

### Binding and mapping with legacy object
```c#
public interface IPerson : IBusinessObject
{
     [MapProperty("person_id")]
     int Id { get; set; }
     [MapProperty("name")]
     string Name { get; set; }
     DateTime DateOfBirth { get; set; }
}     

public class PersonLegacy
{
     public int person_id { get; set; }
     public string name { get; set; }
     public DateTime DateOfBirth { get; set; }
}

var person_legacy = new PersonLegacy 
{ 
      person_id = 12345, 
      name = "John Doe", 
      DateOfBirth = new DateTime(1980, 1, 10) 
};

var bound_legacy = ObjectFactory.Bind<PersonLegacy, IPerson>(person_legacy);
bound_legacy.Name = "John Doe Sr.";
// This is valid since bound_legacy is a wrapper around person_legacy
Debug.Assert(bound_legacy.Name == person_legacy.Name);
 
var mapped_legacy = ObjectFactory.Map<PersonLegacy, IPerson>(person_legacy);
mapped_legacy.Name = "John Doe Jr.";
// The following will cause an assertion to fail
Debug.Assert(mapped_legacy.Name == person_legacy.Name);
```

### Binding and mapping with anonymous object
```c#
public interface IPersonReadOnly : IBusinessObject
{
     [MapProperty("person_id")]
     int Id { get; }
     [MapProperty("name")]
     string Name { get; }
     DateTime DateOfBirth { get; set; }
}  

var person_anonymous = new { person_id = 12345, name = "John Doe" };
var bound_anonymous = ObjectFactory.Bind<IPersonReadOnly>(person_anonymous);
var mapped_anonymous = ObjectFactory.Map<IPerson>(person_anonymous);
// The following line will throw an exception since anonymous type properties are read-only
var bound_anonymous_error = ObjectFactory.Bind<IPerson>(person_anonymous); // ERROR!
```