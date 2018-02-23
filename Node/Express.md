# Express
Express is a Node Library for building MVC web applications.

## install
use npm to install express-generator, typcally globally.

this installs a script: express. Use express --version to check the version.

note that this is a script to create outline expess applications.
the express library will be a dependency in the packages.json file.

## create project
The express command will create the basic project outline.

`express appname` will create an express application skeleton in a folder called appname
in the current directory.

By default the application will use the Jade template engine.
(now called pug)

the following flags can be used to modify the output:

--git               add a .gitignore file
--css less | sass   add css template processing - default is plain old css.
--<<various othe template engines>>

## default project structure
.
├── app.js
├── bin
│   └── www
├── package.json
├── public
│   ├── images
│   ├── javascripts
│   └── stylesheets
│       └── style.css
├── routes
│   ├── index.js
│   └── users.js
└── views
    ├── error.jade
    ├── index.jade
    └── layout.jade

## run
the command `npm install` will be required after generation to download the required packages.
(from the root of the project folder - e.g. appname)

    cd testapp && npm install

run with 

    SET DEBUG=testapp:* & npm start

this will start the projects webserver on port 3000 by default.


