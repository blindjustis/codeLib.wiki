# Using Windows Authentication on a Web Farm

This may not be complete. It does however work.

Use the same Domain user for the app pools on the ARR server (arr.x.com) and on each of the web farm servers (wf0.x.com, wf1.x.com ...)
Note that this requires all the applications on each server to use the same USER for their app pools.

Kerberos works by binding a service name for each machine to the app pool user so that Kerberos tickets can be sent to them.

The service name is called an SPN (Service Principal name).

In this scenario they take the form HTTP/name where name is the name of the server.
It is safest to bind both the netbios name and the FQDN of each server.

## Note that this name is used to select a user, to select a password to encrypt a ticket - so can only be bound to a single user.
If the app pool user is XDOMAIN\DevSQLUser:

SETSPN -S HTTP/arr XDOMAIN\DevSQLUser
SETSPN -S HTTP/arr.x.com XDOMAIN\DevSQLUser

SETSPN -S HTTP/wf0 XDOMAIN\DevSQLUser
SETSPN -S HTTP/wf0.x.com XDOMAIN\DevSQLUser

SETSPN -S HTTP/wf1 XDOMAIN\DevSQLUser
SETSPN -S HTTP/wf1.x.com XDOMAIN\DevSQLUser

## Reboot all the web servers to clear any authentication caches before proceeding.
This can be done by a domain admin at any machine connected to the doamin - the data is added to the USER's account:

ex response:

    Checking domain DC=CashfacSolutions,DC=com

    Registering ServicePrincipalNames for CN=DevSQLUser,OU=Shared Users,OU=Service Accounts,OU=Users,OU=Livingston,DC=CashfacSolutions,DC=com
            HTTP/VMLIVW12IIS1
    Updated object


Note that SETSPN -S is used as this will check that a duplicate is not being created (see note above)

Further this requires a windows server later than XP/2003, 
and in 2012 server and later the windows authentication option on the web farm servers (once enabled)
requires the option to use kernel authetication turned OFF in the advanced options. 
(This appears in the task pane after enabling the windows authentication)