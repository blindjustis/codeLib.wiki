# Node Projects
In the root folder of a node application is a `package.json` file.

it is a json file:
``` json
{
    "name" : "<<applicationName>>",
    "version" : "<<a.b.c>>",                // version is typically prefixed with ~
                                            // which means use highest patch version (c)
                                            // for the version a.b
    "private" : true,                       // prevents npm from publishing it as a public package
    "scripts" : {
        "start" : "<<start cmd>>"
    },
    "dependencies" :     {
            "<<package name 0>>" : "<<a.b.c version>>", 
            //...
    }
}
```

A node prject is a directory tree with node files and a packages.json file at the root.

The file can be created with `npm init`. This will ask some questions.