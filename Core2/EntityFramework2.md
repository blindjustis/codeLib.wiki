# Entity Framework

Bit of a cheat - some of these work with 1.1

Map an internal field to a column

Given the class

```csharp
public class Book
{
    private Book()
        : this(string.Empty, string.Empty)
    { }
 
    private string _internalState = string.Empty;
    public Book(string title, string publisher)
    {
        Title = title;
        _publisher = publisher;
        _internalState = "initialized";
    }
    private int _bookId = 0;
    public int BookId => _bookId;
 
    public string Title { get; set; }
 
    private string _publisher;
    public string Publisher => _publisher;
 
    public override string ToString() =>
        $"{Title}, {Publisher}, internal state: {_internalState}";
}
```

Note that `BookId` and `Publisher` are read only, and `_internalState` has no exposed property at all.
For the latter example the column will be called "JustABackingField"

```csharp
// in the db context
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Book>().Property(b => b.BookId).HasField("_bookId");
    modelBuilder.Entity<Book>().Property(b => b.Publisher).HasField("_publisher");
 
    modelBuilder.Entity<Book>().Property<string>("JustABackingField").HasField("_internalState");
}
```