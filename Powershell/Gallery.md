# The powershell gallery 

- is a repository of powershell modules.

The modules are downloaded eith the `Install-Module -Name ...` command

NOTE if you need to run `Install-Module` it's name may clash with another installed module.
(see NameClashes.md)

Just prefix the command with the module name:

```powershell
powershellget\Install-Module -Name PowerShellGet -Force
```