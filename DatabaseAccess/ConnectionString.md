# Connection string

## SQL Server

	server=localhost;database=LocalSecurityDatabase;Integrated Security=SSPI

or

	server=localhost;database=TestEvents;User Id =EventQueue; Password=!Aerobat3

note - with EF the whole element looks like 

	<connectionStrings>
		<add name="UtilityServicesContext" providerName="System.Data.SqlClient" connectionString="server=localhost;database=LocalSecurityDatabase;Integrated Security=SSPI" />
		<add name="BrowserContext" providerName="System.Data.SqlClient" connectionString="server=localhost;database=TrunkMVP;Integrated Security=SSPI" />
	</connectionStrings>
	
### Connection string for sqlserver compact edition

  <add name="AppConnString"
            connectionString="Data Source=MyDB.sdf"
            providerName="System.Data.SqlServerCe.4.0" />
