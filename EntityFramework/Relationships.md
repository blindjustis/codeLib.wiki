# Relationships

Parent of many children (Type is Entity):

property

    [InverseProperty(nameof(Child.Parent))]
    public IList<AggrigateChild> Children { get; set; }
    
Child (type Aggrigatechild)

    [ForeignKey(nameof(Entity))]
    public Guid ParentId { get; set; }

    public Entity Parent { get; set; }

Note that after retrieving the parent,
you can update it, and any children, or even add a child,
but to delete a child, delete it from the context collection
or there may be key violations.

## Deletions

removing a child directly:

```csharp
    ctx.Children.Remove(child);
```

The parent will still have the child in its (say) `Children` collection.
For now, the object is still in context and is just marked for deletion.

Calling `ctx.SaveChanges()` will remove the object form the context and 
from the parents collection automatically.

## Adding new children

```csharp
var newParent = new Parent { Id = Guid.NewGuid(), Name = "Fred" };
ctx.Parents.Add(newParent);

var newchild = new Child { Id = Guid.NewGuid(), ParentId = newParent.Id, Name = "Alice" };
ctx.Children.Add(newchild);

Console.WriteLine(newParent.Childrent.Count);
```

Assuming using a suitable contxt - the last line won't throw an exception for the property `children` being null, 
or print 0. The result is 1, despite the new child not being explicitly added to the parent.