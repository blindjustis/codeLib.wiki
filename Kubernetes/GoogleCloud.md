# google cloud for Kubernetes.

Assuming a google account, and the gcloud SDK is installed.

Setup your environment with
```bash
gcloud init
```

Insall the correct version of kubctl with `gcloud components install kubectl`

## Create a cluster
Before the cluster can be created the project needs to be created in gcloud.
The Kubernetes engine API needs to then be enabled for he project.

Note if you create the project through gcloud init it can take a while to actually appear. You can in the mean time create another with the same name - it will get a number tagged on the end and lead to endless confusion.

```bash
gcloud container clusters create <clustername>  --zone europe-west4-b --num-nodes <nodecount> --machine-type <machine type>
```

all one line e.g.

```bash
gcloud container clusters create kubiacluster  --zone europe-west4-b --num-nodes 3 --machine-type f1-micro
```

The response will indicate the external ip of the cluster master.

# Google cloud settings

```bash
gcloud config set project [PROJECT_ID]
gcloud config set compute/zone [COMPUTE_ZONE]
```

These can be overridden with `--project` and `--zone` in individual commands.

