# Using open SSL to create certificates

    openssl genrsa -des3 -out site.key 2048

The command generates the private key, encrypted with Triple-DES and stored in
privacy-enhanced mail (PEM) format, making it ASCII-readable.
You’ll be prompted for a password, which you’ll need for the next task, creating a
certificate-signing request (CSR).

    openssl req -new -key site.key -out site.csr

This is interactive and will ask the site host name etc.

The private key wants a passphrase. The problem is, every time you start up the server
you’ll have to provide this passphrase. Having to provide this passphrase is an issue in
a production system. In the next step, you’ll remove the passphrase from the key.
First, rename the key:

    mv site.key site.key.org

Then type:

    openssl rsa -in site.key.org -out site.key

If you do remove the passphrase, make sure your server is secure by ensuring that the
file is readable only by trusted users/groups.
The next task is to generate the self-signed certificate. The following command creates
one that’s good for 365 days:

    openssl x509 -req -days 365 -in site.csr -signkey site.key -out final.crt