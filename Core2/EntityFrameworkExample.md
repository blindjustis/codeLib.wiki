# Entity Framework Example

```csharp
    using Microsoft.EntityFrameworkCore;
    using System;

    class Program
    {

        public abstract class Account
        {
            protected Account() { }

            protected Account(string Name)
            {
                _id = Guid.NewGuid();
                _name = Name;
            }

            private Guid _id;
            public Guid Id => _id;

            private string _name;
            public string Name => _name;
        }

        public class VatAccount : Account
        {
            private VatAccount() { }

            public VatAccount(string name, Guid link) : base(name) { _link = link; }

            private Guid _link;
            public Guid Link => _link;

            public override string ToString()
            {
                return $"{Id} {Name} {Link} {this.GetType().Name}";
            }
        }

        public class AnalysisAccount : Account
        {
            private AnalysisAccount() { }

            public AnalysisAccount(string name) : base(name) { }

            public override string ToString()
            {
                return $"{Id} {Name} {this.GetType().Name}";
            }
        }

        public class AppDataContext : DbContext
        {
            public DbSet<Account> Accounts { get; set; }

            protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
            {
                //var config = new ConfigurationBuilder()
                //       .SetBasePath(Directory.GetCurrentDirectory())
                //       .AddJsonFile(@"D:\Projects3\DbInhertTest\DbInhertTest\appsettings.json")
                //       .Build();
                //optionsBuilder.UseSqlServer(config["ConnectionStrings:Data"]);

                optionsBuilder.UseInMemoryDatabase();
            }

            protected override void OnModelCreating(ModelBuilder builder)
            {
                builder.Entity<Account>()
                    .Property(b => b.Id).HasField("_id");

                builder.Entity<Account>()
                    .Property(b => b.Name).HasField("_name");

                builder.Entity<VatAccount>()
                    .Property(b => b.Link).HasField("_link");

                builder.Entity<AnalysisAccount>();

                base.OnModelCreating(builder);
                // Customize the ASP.NET Identity model and override the defaults if needed.
                // For example, you can rename the ASP.NET Identity table names and more.
                // Add your customizations after calling base.OnModelCreating(builder);
            }
        }

        static void Main(string[] args)
        {
            using (var ctx = new AppDataContext())
            {
                ctx.Accounts.Add(new AnalysisAccount("One"));
                ctx.Accounts.Add(new VatAccount ("Two" , Guid.NewGuid()));
                ctx.Accounts.Add(new AnalysisAccount ("Tre" ));
                ctx.SaveChanges();

            }

            using (var ctx = new AppDataContext())
            {
                foreach (var item in ctx.Accounts)
                    Console.WriteLine(item);
            }
        }
    }
```