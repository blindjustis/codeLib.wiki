# Vagrant

## Basic commands

	vagrant up
	vagrant ssh   //make sure git\bin is on the path! e.g. path c:\Program Files (x86)\Git\bin;%PATH%
	//shutdown the os interactivly to bring the system down
	
## Configuration
The configuration is stored in `Vagrantfile`

to open ports for access on the Host

	# Create a forwarded port mapping which allows access to a specific port
	# within the machine from a port on the host machine. In the example below,
	# accessing "localhost:8080" will access port 80 on the guest machine, etc.
	config.vm.network "forwarded_port", guest: 80, host: 8080
	config.vm.network "forwarded_port", guest: 4000, host: 9090
