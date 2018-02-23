# Async and EF
Note that you need to have using `using System.Data.Entity;` to use the async api.

The async is typically the last clause:
    var client = await ctx.Clients.FirstOrDefaultAsync(c => c.Name == name);