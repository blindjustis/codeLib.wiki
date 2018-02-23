# Using Bower with Visual Studio

The default behaviour of a non empty web project is to add a .bower.json file.
It also deploys a .bowerrc file that sets the location of the local bower repository to

```json
{
  "directory": "wwwroot/lib"
}
```

so that the whole bower package is deployed to the website content directory.

This has the downside of the whole package being deployed during the publish operation!

A better solution is to start with an empty project, use `bower init` to create a `bower.json`
and then you can use either visual studio, or bower to add packages. These will be downloaded
into the usual `bower_components` directory, and then use gulp to fill the content directory
`wwwroot` with the files you actually want deployed.

So to use gulp to install the components you require in wwwroot:

    npm install gulp --save-dev
    npm install gulp-concat --save-dev
    npm install gulp-uglify --save-dev
    npm install del --save-dev 
    npm install gulp-bower --save-dev 
    npm install gulp-minify-css --save-dev 
    npm install gulp-copy --save-dev
    npm install gulp-sourcemaps --save-dev
    npm install gulp-print  --save-dev
    npm install gulp-watch --save-dev

So you should only need to call the gulp task if you have a new check out or have changed the 
dependencies.

it is best to keep the application source files outside of the wwwroot folder too.
You can use the gulp task to copy (and concat etc.) the files to the output directory.

you can set up a watcher to do this automatically if required.

```javascript
gulp.task('watch', function () {
    return gulp.watch(config.src, ['scripts']);
});
```

Note that if you use the visual studio add in you can attach gulp tasks to events
such as the solution loaded or after the build.