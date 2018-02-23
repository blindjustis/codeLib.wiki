#Unit Test for Entity Framework

This is using Moq

## Helper
    protected Mock<DbSet<T>> Helper<T>(List<T> dataList) where T : class
    {
        var data = dataList.AsQueryable();
        var optionsDataMock = new Mock<DbSet<T>>();
        optionsDataMock.As<IQueryable<T>>().Setup(m => m.Provider).Returns(data.Provider);
        optionsDataMock.As<IQueryable<T>>().Setup(m => m.Expression).Returns(data.Expression);
        optionsDataMock.As<IQueryable<T>>().Setup(m => m.ElementType).Returns(data.ElementType);
        optionsDataMock.As<IQueryable<T>>().Setup(m => m.GetEnumerator()).Returns(data.GetEnumerator());

        // Async
        optionsDataMock.As<IDbAsyncEnumerable<T>>()
            .Setup(m => m.GetAsyncEnumerator())
            .Returns(new TestDbAsyncEnumerator<T>(data.GetEnumerator()));

        optionsDataMock.As<IQueryable<T>>()
            .Setup(m => m.Provider)
            .Returns(new TestDbAsyncQueryProvider<T>(data.Provider));

        optionsDataMock.Setup(d => d.Add(It.IsAny<T>())).Callback<T>((s) => dataList.Add(s));

        //note - only supports string param include - expression lambda is an extension method - cant be moq ed
        optionsDataMock.Setup(c => c.Include(It.IsAny<string>())).Returns(optionsDataMock.Object);

        return optionsDataMock;
    }

## Example

    var mockCtx = new Mock<TheDbContext>();
    var list = new List<TheDbType>{ /* list of objects */};
    mockCtx.Setup( c => c.DbSetPropertyToMockOfType_TheDbType).Returns( Helper(list).Object);

if this context is used in a query, that data will be taken from the list.

remember, this is not a complete mock - it will support methods that cannnot henerate SQL.