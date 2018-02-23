# Basic KubeCtl

| command | action | example | example result |
| === | === | === | === |
| kubectl get <object> | list instances of type <object> | kubectl get nodes | lists running nodes |
| kubectl describe <object> <name> | get the info on instance <name> of object <object> | kubectl describe node gke-kubia-85f6-node-0rrx | will get the info on the node. would get name from previous command |
| kubectl run <name> --image=<image> --port=8080 --generator=run/v1 | run a container directly without a yaml file | kubectl run kubia --image=blindjustis/kubia --port=8080 --generator=run/v1 | runs the image as a single pod (will download from docker repo) exposing port 8080 and calling it kubia|

The above command would require a service created to expose it properly:

```bash
kubectl expose rc kubia --type=LoadBalancer --name kubia-http
```

this would create a load balancer that would act as a front end for the running pod.

The pod would be listed with `kubectl get pods` the new service with `kubectl get services`

The output from the get services would list the external ip address that is now available to acces the deployed pod.

If you issue the command `kubectl get replicationcontrollers` you will see that currently the pod is scheduled to run as a single instance with one instance (eventually) running.

In this case the replication controller we built is called kubia
You could scale up the number of instances with `kubectl scale rc kubia --replicas=3` (say).

note that the resource types can be shortened replication controller `rc` services `svc` etc
so kubectl get rc would now indicate that 3 instances were intended.

Note that the running cluster has a dashboard that runs at

```bash
kubectl cluster-info | grep dashboard
```

To access the dashboard you will need the username and password obtained with

```bash
gcloud container clusters describe kubia | grep -E "(username|password):"
```
