# To Proxy an application server with apache

run the following two commands (if not run already)

    a2enmod proxy
    a2enmod proxy_http

Add this to the configuration

```xml
<VirtualHost ipaddress:80>
    ServerAdmin shelleyp@burningbird.net
    ServerName shelleystoybox.com
    ErrorLog path-to-logs/error.log
    CustomLog path-to-logs/access.log combined
    ProxyRequests off
    <Location />
        ProxyPass http://ipaddress:2368/
        ProxyPassReverse http://ipaddress:2368/
    </Location>
</VirtualHost>
```

then issue the commands

    a2ensite shelleystoybox.com
    service apache2 reload

Note that the site matches the ServerName
The location is the address and port used by the app server

Note that this doesn not prevent the user accessing the app server directly.
This requires adjusting the servers firewall:

e.g. on ubuntu `iptables -A input -i eth0 -p tcp --dport 2368 -j DROP`

prevents the connection to the app server on port 2368 from eth0.