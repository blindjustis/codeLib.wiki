#Sql Db

To access the db from ssms

Azure Deployment Notes

You need to add a firewall rule to access the databse server. If you don't own the subscription you cant just do it at connection from management studio.

You can do this through portal.azure.com - on the db server, choose `Firewall`.

Your current IP will be showing both in the greyed out psrt of the management studio dialog, and in the portal blade.

## Move a sql db to another pool

```sql
ALTER DATABASE db1 MODIFY ( SERVICE_OBJECTIVE = ELASTIC_POOL (name = [PM125] ));
-- Move the database named db1 to a pool named P1M125  
```