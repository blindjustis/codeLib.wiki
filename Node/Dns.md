#DNS

Node has a built in DNS module `dns`

two useful functions:

`.lookup` gets the ip address

```javascript
dns.lookup('oreilly.com', function(err,address,family) {
    if (err) return console.log(err);
    console.log(address);
    console.log(family);  // 4 or 6 depending on IP version
});
```

you can also supply options (as the second parameter, so `dns.lookup('oreilly.com', options, function(err,address,family) `)to tailor the query
you only need to provide the options you are interested in:

```javascript
{
    family: 4, // 4 or 6
    hints: 0, // a number => getaddrinfo flags
    all: true //return all addresses default false
}
```

`.resolve` gets various dns configuration values

```javascript
dns.resolve('oreilly.com','MX', function(err,records) {
    if (err) return err;
    console.log(records);
});
```

It supports A AAAA MX TXT SRV PTR NS CNAME SOA
(AAAA is ip6 A)


