###### DTO definition
     public interface IPerson : IBusinessObject
     {
         [MapProperty("person_id")]
         int Id { get; set; }
         [MapProperty("name")]
         string Name { get; set; }
         DateTime DateOfBirth { get; set; }
     }

###### Binding to legacy object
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