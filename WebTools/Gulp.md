# Gulp is a build tool
the contents of `gulpfile.js` is a node program.

See the notes for gulp 4 below, but the most important thing is to make sure that
each task signals it's complete. (irrespective of the gulp version)

each gulp task gets a callback parameter. Either call that or return the result of the gulp operation.
or you will be wondering why some tasks dont get called.

The command line tools are installed with `npm install -g gulp-cli`

It uses the module `gulp` that needs to be installed with `npm`.
it is normally installed local to the project.

`npm install --save-dev gulp` (note that it is a tool; so saved into the package.json
with `--save-dev`)

while gulp 4 is in pre release, it can be installed with `npm install --save-dev gulpjs/gulp.git#4.0`

Most built in `gulp` functions return a promise or stream and you dont need to do the stuff in `Note on Gulp 4`

many of the gulp plugins need to be installed with npm too:
`npm install --save-dev gulp-uglify`

## src uglify dest
Example gulp task with a pipe: 

```javascript
var gulp = require('gulp');
var uglify = require('gulp-uglify');

gulp.task('uglify', function() {
    return gulp.src('app/scripts/**/*.js')  //turns the files matching the glob into a stream of streams
    .pipe(uglify())                         // optimise for download
    .pipe(gulp.dest('dist'));               // writes the stream of streams into a directory
});
```

this would be run with `gulp uglify`.

uglify optimises the javascript for download - it needs the npm package `gulp-uglify` which would be saved with `--save-dev`

`src` creates a stream of `vinyl` objects, which are the files datastream and the original filename.

## concat

```javascript   
var gulp = require('gulp');
var concat = require('gulp-concat');

gulp.task('scripts', function() {
    return gulp.src('app/scripts/**/*.js')
    .pipe(concat('bundle.js'))
    .pipe(gulp.dest('dist'));
});
```

This will conatenate ALL the files into a single file called `bundle.js` and write it out to the directory dest.

install with `npm install --save-dev gulp-concat`.

## Gulp 4

In earlier versions task dependencies were expressed like

`gulp.task('taskname', ['dependentTask', ...], function(){ ... });`

Now a function is used to create either a parallel or sequential execution of
the dependent/related  tasks (note the use of done() - see below):

```javascript
gulp.task('one', function(done) {
  // do stuff
  done();
});

gulp.task('two', function(done) {
  // do stuff
  done();
});

gulp.task('taskname', gulp.series('one', 'two', function(done) {
  // do more stuff
  done();
}));
```

## Note on Gulp 4
If your task ends with :

    [11:51:32] The following tasks did not complete: test, hello
    [11:51:32] Did you forget to signal async completion?

say.

Since your task might contain asynchronous code you have to signal gulp when your task has finished executing (= "async completion").

In Gulp 3.x you could get away without doing this. 
If you didn't explicitly signal async completion gulp would just assume that your task is synchronous 
and that it is finished as soon as your task function returns. 
Gulp 4.x is stricter in this regard. You have to explicitly signal task completion.

You can do that in five ways:
1. Return a Stream

This is not really an option if you're only trying to print something, 
but it's probably the most frequently used async completion mechanism since you're usually working with gulp streams. 
Here's a (rather contrived) example demonstrating it for your use case:

```javascript
var print = require('gulp-print');

gulp.task('message', function() {
  return gulp.src('package.json')
    .pipe(print(function() { return 'HTTP Server Started'; }));
});
```

2. Return a Promise

This is a much more fitting mechanism for your use case. Note that most of the time you won't have to create the Promise object yourself, 
it will usually be provided by a package (e.g. the frequently used del package returns a Promise).

```javascript
gulp.task('message', function() { 
  return new Promise(function(resolve, reject) {
    console.log("HTTP Server Started");
    resolve();
  });
});
```

3. Call the callback function

This is probably the easiest way for your use case: gulp automatically passes a callback function to your task as its first argument. 
Just call that function when you're done:

```javascript
gulp.task('message', function(done) {
  console.log("HTTP Server Started");
  done();
});
```

4. Return a child process

This is mostly useful if you have to invoke a command line tool directly because there's no node.js wrapper available. 
It works for your use case but obviously I wouldn't recommend it (especially since it's not very portable):

```javascript
var spawn = require('child_process').spawn;

gulp.task('message', function() {
  return spawn('echo', ['HTTP', 'Server', 'Started'], { stdio: 'inherit' });
});
```

5. Return a RxJS Observable.

I've never used this mechanism, but if you're using RxJS it might be useful. 
It's kind of overkill if you just want to print something:

```javascript
var Observable = require('rx').Observable;

gulp.task('message', function() {
  var o = Observable.just('HTTP Server Started');
  o.subscribe(function(str) {
    console.log(str);
  });
  return o;
});
```

