# NuGet

If powershell scripts that are part of the insall of a package fail because of execution policy - run powershell,

run `start-job { Set-ExecutionPolicy RemoteSigned } -RunAs32 | wait-job | Receive-Job`

restart visual studio

And you should be good to go.