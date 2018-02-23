# Configuring ssh 

# SSH for linux
Setting up ssh for use with github etc.

open a git bash shell (the sourcetree/git one will do in windows).

make sure ssh is installed: `ssh - version`

note that the configuration will be stored in `~/.ssh` which is a hidden directory
so use ls -a to check stuff.

## Create a default identity
`ssh-keygen` and follow the defaults. 

this will generate a key pair : `id_rsa`

## configure
edit or create `~/.ssh/config`
Add the following text (example is assuming the use of the default identity created above.
And we are configuring for bitbucket.org)

```
Host bitbucket.org
 IdentityFile ~/.ssh/id_rsa
```

NOTE the single space at the start of the second line.

Then create/edit `~/.bashrc` to start the key agent automatically:

```bash
SSH_ENV=$HOME/.ssh/environment
  
# start the ssh-agent
function start_agent {
    echo "Initializing new SSH agent..."
    # spawn ssh-agent
    /usr/bin/ssh-agent | sed 's/^echo/#echo/' > "${SSH_ENV}"
    echo succeeded
    chmod 600 "${SSH_ENV}"
    . "${SSH_ENV}" > /dev/null
    /usr/bin/ssh-add
}
  
if [ -f "${SSH_ENV}" ]; then
     . "${SSH_ENV}" > /dev/null
	 ps -ef | grep ${SSH_AGENT_PID} | grep ssh-agent$ > /dev/null || {
	    start_agent;
	}
else
    start_agent;
fi
```

You will need to restart your terminal to make sure these settings are used.
You may get a warning about no .profile etc., but this will be automatically fixed.

You will be asked to enter the passphrase running the shell for the first time.
The agent will keep running so you only need to enter it once per session.

You can list identities with `ssh-add -l`.

## Using th identity with bitbucket

get the public key with `cat ~/.ssh/id_rsa.pub` (assuming the default id is used.)

Under `account / security / ssh` in the ui, you can add keys to your account.
Just pate the output of the command and give it a name.

You can have multiple keys (per machine, perhaps ones for scripts)

### check the login works
`ssh -T git@bitbucket.org` it may require you to accept a key from bitbuket.
It will indicate the user you will authenticate as.

##setup sourcetree
From the menu pick `Tools / Create or import ssh keys`

from here you can load the private key file (the non .pub) version of your id.
**note** you will need to save it in the .pvk format to load into pagent.
And I think you need to load it into pagent. _ try it if the clone fails.

You should now be able to use the clone into sourcetree links.


## Final step

Add the following environment variable `GIT_SSH`  with the path and file name
of plink.exe as the value. This will allow git e.g. in Visual Studio Code 
access tot he ssh login credentials.

Note that the values dialog has the option to navigate to the file to get the path right.

# SSH for windows

Run `putty-gen`
select SSH-2 RSA and at least 2048 bits
Click Generate button and move mouse in the blank space above it
When the keys are generated: save both the public and the private key
If you set a passphrase on the private key you will use it during login
Note that you can load the private key in `putty-gen` and save it again to change the passphrase.

Use sftp to copy the public key to the server, **or** use a normal putty session,
`vi ~/.ssh/authorized_keys2`
hit `i` for insert
Copy the public key from the `putty-gen` window and paste it into the vi editor.
hit `esc w q`
`chmod 600 ~/.ssh/authorized_keys2`

if you have to create `~/.ssh` remember to set the rights to `700`
if you need to install ssh `sudo apt-get install openssh-server openssh-client`

In `putty`
configure server in session panel
set username under connection > Data
set private key under connection > SSH > Auth

Give the session a name and hit save.

select the open button to test.
