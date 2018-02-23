# Visual Studio Notes

## Can't create a project 

Getting Access denied (Exception from HRESULT: 0x80070005 (E_ACCESSDENIED))

or silence on trying to create a new project:


*    Shutdown all instances of Visual Studio
    
*    Delete %LocalAppData%\Microsoft\VisualStudio\15.0_f4938f75\privateregistry.bin file (the ID after 15.0_ may be different per machines)
    
*    Start VS as normal user
