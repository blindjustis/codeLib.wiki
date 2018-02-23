# Entity Framework Attributes

## Multi Column Keys
Use the order property of the `Column` attribute with multiple `Key` attributes

    [Key]
    [Column(Order = 1)]
    public System.Guid UserIdentityID { get; set; }

    [Key]
    [Column(Order = 2)]
    public string ApplicationURI { get; set; }