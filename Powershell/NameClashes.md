# Name clashes in powershell

Name clashes can be dealt with by prefixing the command with the module name.

typical example:

```powershell
Install-Module -Name PowerShellGet -Force
```

is an attempt to update the `PowerShellGet` module.
It is intended to use the `Install-Module` cmd that is part of the `PowerShellGet` module as it happens.

If you have azure tools installed there is another package that will have installed a `Install-Module`
that will override the one for the powershell gallery (the intended module)

I will in this case result in the error:

```
Install-Module : A parameter cannot be found that matches parameter name 'Name'.
At line:1 char:16
+ Install-Module -Name PowerShellGet -Force
+                ~~~~~
    + CategoryInfo          : InvalidArgument: (:) [Install-Module], ParameterBindingException
    + FullyQualifiedErrorId : NamedParameterNotFound,Install-Module
```

This can be overrcome by prefixing the command with the package name:

```powershell
powershellget\Install-Module -Name PowerShellGet -Force
```
