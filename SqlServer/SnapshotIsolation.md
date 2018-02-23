# Snapshot Isolation

Make sure there are no connections open to the database then:

```sql
    ALTER DATABASE databasename
    SET ALLOW_SNAPSHOT_ISOLATION ON

    ALTER DATABASE databasename
    SET READ_COMMITTED_SNAPSHOT ON
```

To check you can use

```sql
    SELECT snapshot_isolation_state_desc from sys.databases 
    where name='database name being checked' 
```

or to see all

```sql
SELECT name, snapshot_isolation_state, snapshot_isolation_state_desc, is_read_committed_snapshot_on from sys.databases 
```