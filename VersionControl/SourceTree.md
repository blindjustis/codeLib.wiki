# Source tree

## On Windows

### SSH

1. Create a key pair - run the sourcetree bash terminal and run ssh-keygen
1. In Tools/Options set Sourcetree to use openSsl for ssh, and import the pair file (not a .ppk) i.e. the id.rsa file you get by default with the key pair. If the file has a pass phrase you will get a command window popup asking for it.
1. use the installed git for windows rather than the sourcetree one.

Note that this configuration works for visual studio online too.

It's not obvious, but the key file field can take multiple entries separated by ;
It will add the ; if you select add key from the tools menu.