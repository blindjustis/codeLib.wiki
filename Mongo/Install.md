#Install MongoDB
depends on linux version. This is for those based on ubuntu trusty

    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927

    echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list

    sudo apt-get update

note if there is a key issue - check against the key reqquested in step 1
if it is different - request that key

then
    sudo apt-get install mongodb-org


