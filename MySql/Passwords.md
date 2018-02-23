# passwords

Note that the default root password for mysql is blank!

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass';
```

You can create new users with

```sql
GRANT ALL PRIVILEGES ON *.* TO 'username'@'localhost' IDENTIFIED BY 'password';
```

Note that to get a command line login use (the -p means the password will be asked for.):

```bash
mysql -u username -p
```

You can list users with:

```sql
SELECT user FROM mysql.user GROUP BY user;
```

And they can be deleted like other databse objects, so

```sql
DELETE FROM mysql.user WHERE user = 'username';
```
