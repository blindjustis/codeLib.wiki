#Joins

##Inner Joins
with collection1, collection2, where collection2 has a property ParentId => collection1.Id

    collection1.Join(collection2, c1 => c1.Id, c2 => c2.ParentId, (c1, c2) => new { C1 = c1, C2 = c2})

will result in a collection with the inner join.

##LeftOuterJoin
same collections

    collection1.GroupJoin(collection2, c1 => c1.Id, c2 => c2.ParentId, (c1, collectionOfC2) => new { C1 = c1, Links = collectionOfC2})

note the result is an object per item in collection1, with a collection property containing all (if any) of the linked
items from collection2. Note that you can use this with a SelectMany ro project each joined pair, and restrict based on 
Links.Count > 0 if you want the inner join, but one to many as a group.


