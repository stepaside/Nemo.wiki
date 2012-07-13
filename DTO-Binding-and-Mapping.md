###### Bind vs. Map
 * Bind generates dynamic proxy adapter which wraps an original instance thus forcing the same access on wrapping matched properties
 * Map creates an instance an then generates a dynamic method to facilitate copying of data for matched properties

###### Binding to legacy object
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
     var mapped_legacy = ObjectFactory.Map<PersonLegacy, IPerson>(person_legacy);

###### Binding to anonymous object
     public interface IPersonReadonly : IBusinessObject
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