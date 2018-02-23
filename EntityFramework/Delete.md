# Deletes

fetch object - remove from collection.

If object is concurrently deleted in another context - the delete will throw a concurrency exceptio
If the object has a Timestamp field and is updated concurrently in another context - the delete will throw a concurrency exceptio

Child objects will be deleted by cascade