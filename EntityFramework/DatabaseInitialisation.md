# Database Initialisation

## The DbContext
###C onstructor
The general db initialisation can be set with

    Database.SetInitializer<AppDataContext>(new AppDataContextInitializer());

Where `AppDataContext` is the context class and `AppDataContextInitializer` is 
derived from either `DropCreateDatabaseIfModelChanges<AppDataContext>` , 
`CreateDatabaseIfNotExists<AppDataContext>`, `DropCreateDatabaseAlways<AppDataContext>`, 
`MigrateDatabaseToLaterVersion<AppDataContext>` or `NullDatabaseInitializer<AppDataContext>`

`MigrateDatabaseToLaterVersion` is used with database code first migrations
`NullDatabaseInitializer` prevents database creation.

The class can override the `Seed` Method to perform data inserts:

    protected override void Seed(AppDataContext context)
    {
        //use the context to set up static data
        base.Seed(context);
    }

## The `OnModelCreating` Method of the DbContext class
The constructed schema mapping can be modified in the `OnModelCreating` method:

    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        modelBuilder.Conventions.Remove<OneToManyCascadeDeleteConvention>();
    }


## Example

    public class AppDataContext : DbContext
    {
        /// <summary>
        /// Initialises a new instance of the <see cref="AppDataContext"/> class.
        /// </summary>
        public AppDataContext()
            : base("data")
        {
            Database.SetInitializer<AppDataContext>(new AppDataContextInitializer());
        }
        
        protected override void OnModelCreating(DbModelBuilder modelBuilder)
        {
            modelBuilder.Conventions.Remove<OneToManyCascadeDeleteConvention>();
        }
    }

    public class AppDataContextInitializer 
    #if DEBUG
        : DropCreateDatabaseIfModelChanges<AppDataContext>
    #else
        : CreateDatabaseIfNotExists<AppDataContext>
    #endif
    {
        /// <summary>
        /// Seeds the specified context.
        /// </summary>
        /// <param name="context">The context.</param>
        protected override void Seed(AppDataContext context)
        {
            UserEntity.SeedUsers(context);
            base.Seed(context);
        }
    }