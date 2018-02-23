# rvm

The ruby version manager

## Install
make sure curl is installed

fetch keys:

    sudo gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3

Install with 
    
    sudo curl -sSL https://get.rvm.io | sudo bash -s stable

Add users to the rvm group

    sudo adduser david rvm

//logout and in if it is the current users

make sure to run before running commands, set up your environment:

    source /home/david/.rvm/scripts/rvm    

## Commands    
show available ruby versions for installation   
    
    rvm list known
    
install a version

    rvm install 2.3
    
set the default version

    rvm use 2.2.4 --default
    
    