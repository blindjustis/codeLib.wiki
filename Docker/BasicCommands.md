# Docker basic commands

## simple run of a container

Run a container (will download from configured repositories if not currently downloaded)

`docker run <image>  <parameter>`

The image argument is in the format <imagename>:<tag>
No tag will result in the latest version running.

Example

```bash
docker run busybox echo "Hello World"
```

## Building a docker image from an existing image

With the following js file (app.js):

```javascript
const http = require('http');
const os = require('os');
console.log("Kubia server starting...");
var handler = function(request, response) {
  console.log("Received request from " + request.connection.remoteAddress);
  response.writeHead(200);
  response.end("You've hit " + os.hostname() + "\n");
};
var www = http.createServer(handler);
www.listen(8080);
```

And the following docker file int the same directory:

```docker
FROM node:7
ADD app.js /app.js
ENTRYPOINT ["node", "app.js"]
```

where the `FROM` clause indicates the initial image to include in the build

the container build would be:

```bash
docker build -t <name> .
```

Which would use the local docker file and build a container called `<name>`.

The image is stored in the local repository.

## List images

`docker images` will list all the locally stored images

##R un a container properly

To run this container properly, youwould use:

```bash
docker run --name <nameofrunning process> -p 8080:8080 -d <image>
```

This will run the container called `<image>` giving the running process the name `<nameofrunning process>`. It would also map the port (inside the container) 8080 to the port 8080 on the local machine.

The process names that are running can be listed with `docker ps`

## fetching detailed information on a running container

`docker inspect <nameofrunning process>`

## To execute a shell you can interact with in a running container

`docker exewc -it <nameofrunning process> bash`

(assumes the container has bash available) The -it keeps stdin open and assigns it to a tty.

If you run ps aux in this shell you will notice that unlike a vm, very little is running in this container.

## A container can be halted from the outside

`docker stop <nameofrunning process>`

## You can publish a container to the configured repository

```bash
docker tag <name> <dockerusername>/<name>
docker login
docker push <dockerusername>/<name>
```

The image can now be deployed from the repository to the cluster of choice.

Since the default is a public repo, eveyone could type 
`docker run -p 8080:8080 <dockerusername>/<name>`

and run the image on their machine.




