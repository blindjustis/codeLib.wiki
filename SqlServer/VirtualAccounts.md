# Virtual Accounts

The various services installed with sql server on windows 7 and above, use virtual accounts.
No password is required on adding such a user to a service, it is automatically managed.

If you need to add permissions to (say) a directory for the user, make sure the `location` is
set to the local machine before typing in the name of the virtual account e.g. `NT Service\SQLAgent$SQL2014`
in the name lookup dialog.