# Minikube

Minikube is a local single node kubernetes cluster for testing.

```bash
curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.23.0/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

Note that the above is a single line of code, and includes the version (0.23) and the deployment os (mac)

You can now start it with `minikube start` It will take a while. Once started the cluster will run in the background.

To interact with the cluster you will need to install the kubernetes client

```bash
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/darwin/amd64/kubectl && chmod +x kubectl && sudo mv kubectl /usr/local/bin/
```

see above caveats

Note that running the cluster will configure it as the target for kubectl

`kubectl cluster-info` will indicae the cluster status.

If you want to log into the minikube vm use `minikube ssh` Note that this is logging into the node not a container running on the node.

Shutdown the cluster with `minikube stop`

To access the dashboard in minikube use `minikube dashboard`