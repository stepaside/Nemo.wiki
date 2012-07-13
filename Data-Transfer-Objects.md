`public interface ICustomer : IBusinessObject
{
    [PrimaryKey, MapColumn("CustomerID")]
    string Id { get; set; }
    string CompanyName { get; set; }
    IList<IOrder> Orders { get; set; }
}`