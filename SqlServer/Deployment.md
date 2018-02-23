# Configure Sql server for external access
Run Sql Server Configuration
Enable TCP-IP for the instance

run WF.MSC
(use ALT-HOME insead of WIN for WIN then R in a remote session)

If it is the Default instance (not really named)
Create  a new incomming connection rule for TCP PORT 1433

If it is a named instance
Create an Incomming Connection rule for the Program
e.g.
%ProgramFiles%\Microsoft SQL Server\MSSQL13.SQL2016\MSSQL\Binn\sqlservr.exe
(this will use dynamic port assignments by default.
Changing the port doesn't seem to work)

where SQL2016 is the named instance

And create a rule for UDP PORT 1434
for the browser.

Run the computer browser, it will need to be enabled through the normal service manager
You cant do it from the Sql Server Configuration