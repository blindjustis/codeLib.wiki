# Handling unix and windows in a node application

To hadle the differences in path format use the internal module `path`:

```javascript
var path = require('path');
pathname = path.normalize(base + req.url); //say
```
Node provides a module `os` to query the details fo the local environment:

```javascript
var os = require('os');
console.log('Using end of line' + os.EOL + 'to insert a new line');
console.log(os.endianness());
console.log(os.tmpdir());
console.log(os.homedir());
console.log(os.freemem());
console.log(os.loadavg());
console.log(os.totalmem());
console.log(os.cpus());
```

The os.loadavg() function is specific to Unix; it just returns zeros for Windows. It’s
the 1-, 5-, and 15-minute load averages, which reflect system activity. To get a percentage,
multiply the three numbers by 100. The memory functions os.freemen()
and os.totalmem() return memory in bytes.

os.cpus(), returns information about the machine’s CPUs. It
returns the number of milliseconds the CPU spent in user, nice, sys, idle, and irq.
If you’re not familiar with the concepts, the user value is the amount of time the CPU
spent running user space processes, idle is how often the CPU was idle, and sys is
how much time the CPU spent on system processes (kernel). The nice value reflects
how much of the user space processes were niced: priority adjusted so the process
doesn’t run as frequently. The irq is an interrupt request for service at the hardware
level.

Given the curent state of the `fs.FSWatcher` an alternative is the external `chokidar` module.
(it's used by gulp BTW)

```javascript
var chokidar = require('chokidar');

var watcher = chokidar.watch('.', {
    ignored: /[\/\\]\./,
    persistent: true
});

var log = console.log.bind(console);

watcher
.on('add', function(path) { log('File', path, 'has been added'); })
.on('unlink', function(path) { log('File', path, 'has been removed'); })
.on('addDir', function(path) { log('Directory', path, 'has been added'); })
.on('unlinkDir', function(path) { log('Directory', path, 'has been removed'); })
.on('error', function(error) { log('Error happened', error); })
.on('ready', function() { log('Initial scan complete. Ready for changes.'); })
.on('raw', function(event, path, details) {log('Raw event info:', event, path, details); });

watcher.on('change', function(path, stats) { if (stats) log('File', path, 'changed size to', stats.size);});
```

