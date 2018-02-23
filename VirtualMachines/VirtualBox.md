# Virtualbox

## Linux

### Shared folders
Users need to be in the group vboxsf to access the folder

    sudo adduser david vboxsf

### Window manager software rendering
To prevent the window manager using software rendering, make sure the
virtual box has 3d acceleration turned on, and guest extensions installed.
(the correct version for the version of virtual box.)
