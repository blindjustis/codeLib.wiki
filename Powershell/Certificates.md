# Certificates in powershell
Here we look for the machines ssl cert, but the subject could be anything
In this case it extracts the thumbprint

	$computerName = $Env:Computername
	$domainName = $Env:UserDnsDomain
	write-host "CN=$computername.$domainname"
	$getCert = Get-ChildItem -path cert:\LocalMachine\My | where { $_.Subject -match "CN\=$Computername\.$DomainName" }
	$getCert.thumbprint
	
To search the whole container using freindly name

	$getCert = Get-ChildItem -Recurse Cert: | Where-Object {$_.FriendlyName -eq "MyCert"}
	$certHash = $getCert.Thumbprint
	
Note that all the files for a cert are stored in `C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys\`

	$thumbprint = ...
	$keyName=(((Get-ChildItem Cert:\LocalMachine\My | Where-Object {$_.Thumbprint -like $Thumbprint}).PrivateKey).CspKeyContainerInfo).UniqueKeyContainerName
	$keyPath = "C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys\"
	$fullPath=$keyPath+$keyName
	$acl=Get-Acl -Path $fullPath
	$permission="NT AUTHORITY\NETWORK SERVICE","Read","Allow"
	$accessRule=new-object System.Security.AccessControl.FileSystemAccessRule $permission
	$acl.AddAccessRule($accessRule)
	Set-Acl $fullPath $acl

To set access as an alternative to `findprivatekey.exe` and `cacls.exe` for network service (for example)