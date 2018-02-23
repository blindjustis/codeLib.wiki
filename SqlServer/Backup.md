# Backup

Default backup location for an SQL Server instance is stored in the registry at:

    HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Microsoft SQL Server\MSSQL10_50.SQL2008\MSSQLServer
    
where `MSSQL10_50.SQL2008` is the version and instance. In this case Sqlserver 2008 R2 (MSSQL10_50) and 
an instance name of SQL2008.

The Key is BackupDirectory

It can also be changed in the GUI for SQL Server 2014