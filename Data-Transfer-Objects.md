All data transfer objects must implement _IBusinessObject_ marker interface.

###### As interface     
     public interface ICustomer : IBusinessObject
     {
         [PrimaryKey, MapColumn("CustomerID")]
         string Id { get; set; }
         string CompanyName { get; set; }
         IList<IOrder> Orders { get; set; }
     }

###### As class 
     public class Customer : IBusinessObject
     {
         [PrimaryKey, MapColumn("CustomerID")]
         public string Id { get; set; }
         public string CompanyName { get; set; }
         public IList<IOrder> Orders { get; set; }
     }    