# Decryption of stored procs in SQL Server

Sample encrypted stored proc:

```sql
SET NOCOUNT ON
GO

ALTER PROCEDURE dbo.TestDecryption WITH ENCRYPTION AS
BEGIN
 PRINT 'This text is going to be decrypted'
END 
GO
```

The encryption XORs the stored proc with a pattern, but always uses the same pattern.
So by creating a stored proc of the requied length, which has known text and XORing
with the encrypted stored proc propery, the original text can be extracted.

The only issue si that the encrypted text can only be accessed over an admin connection.

Run (on the server, and as a user with access the the `sysadmin` role)

`sqlcmd -S .\sql2014 -A -d TestAreaX`

The -A is the admin connection. Note there can only be one admin connedtion at a time.

## The Decryption
SQL Server uses a pattern that is generated from the object_id and teh object_type of the encrypted object. 

Note that this is for the proc `TestDecryption`
And only works with stored procs. functions would need `@procedureHeader` that matches the original function.

Also - it wont work for definitions over multiple pages (4K).

```sql
SET NOCOUNT ON
GO

DECLARE @encrypted NVARCHAR(MAX)
SET @encrypted = ( 
 SELECT imageval 
 FROM sys.sysobjvalues
 WHERE OBJECT_NAME(objid) = 'TestDecryption' )
DECLARE @encryptedLength INT
SET @encryptedLength = DATALENGTH(@encrypted) / 2

BEGIN TRAN

DECLARE @procedureHeader NVARCHAR(MAX)
SET @procedureHeader = N'ALTER PROCEDURE dbo.TestDecryption WITH ENCRYPTION AS '
SET @procedureHeader = @procedureHeader + REPLICATE(N'-',(@encryptedLength - LEN(@procedureHeader)))
EXEC sp_executesql @procedureHeader
DECLARE @blankEncrypted NVARCHAR(MAX)
SET @blankEncrypted = ( 
    SELECT imageval 
    FROM sys.sysobjvalues
    WHERE OBJECT_NAME(objid) = 'TestDecryption' )

ROLLBACK  --get the old proc back (we overwrote it with ----)

SET @procedureHeader = N'CREATE PROCEDURE dbo.TestDecryption WITH ENCRYPTION AS '
SET @procedureHeader = @procedureHeader + REPLICATE(N'-',(@encryptedLength - LEN(@procedureHeader)))

DECLARE @cnt SMALLINT
DECLARE @decryptedChar NCHAR(1)
DECLARE @decryptedMessage NVARCHAR(MAX)
SET @decryptedMessage = ''
SET @cnt = 1

WHILE @cnt <> @encryptedLength
BEGIN
  SET @decryptedChar = 
      NCHAR(
        UNICODE(SUBSTRING(
           @encrypted, @cnt, 1)) ^
        UNICODE(SUBSTRING(
           @procedureHeader, @cnt, 1)) ^
        UNICODE(SUBSTRING(
           @blankEncrypted, @cnt, 1))
     )
    SET @decryptedMessage = @decryptedMessage + @decryptedChar
    SET @cnt = @cnt + 1
END
SELECT @decryptedMessage

GO
```

