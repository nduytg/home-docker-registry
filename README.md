# Dockerhub Local Registry Home Lab

Self-hosting a Docker registry is a great way to peek behind the curtain of Docker Hub and learn how image distribution actually works on Kubernetes. This project walks through the entire journey—from spinning up a local cluster to operating a highly-available registry with Redis caching, TLS, and retention automation. And yes, we'll keep it hands-on and fun along the way.

## Table of Contents
1. [Repository Layout](#repository-layout)
2. [Prerequisites](#prerequisites)
3. [Quick Start](#quick-start)
4. [Detailed Walkthrough](#detailed-walkthrough)
   1. [Spin Up Minikube](#spin-up-minikube)
   2. [Enable the Dashboard](#enable-the-dashboard)
   3. [Deploy the Registry](#deploy-the-registry)
   4. [Expose the Registry Service](#expose-the-registry-service)
   5. [Persistent Volumes](#persistent-volumes)
   6. [TLS Certificates](#tls-certificates)
   7. [Ingress](#ingress)
   8. [Redis & Replication](#redis--replication)
   9. [Retention Script](#retention-script)
5. [Notable Issues](#notable-issues)
6. [Further Improvements / TODOs](#further-improvements--todos)
7. [References](#references)

## Repository Layout

```
./
├── docker-registry      # Kubernetes manifests for the registry deployment
├── ingress-certs        # Self-signed TLS material for the ingress
├── redis                # Redis deployment and configuration
├── retention-script     # Go-based image retention helper
└── .github              # YAML linting GitHub Action
```

## Prerequisites

You will need the following on your workstation:

* [Minikube](https://minikube.sigs.k8s.io/docs/start/)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (used as the Minikube driver for predictable LoadBalancer behavior on macOS)
* [kubectl](https://kubernetes.io/docs/tasks/tools/) (Minikube bundles it, but an alias makes life easier)
* Docker CLI for building, tagging, and pushing images

## Quick Start

Already comfortable with Kubernetes? Fire off the commands below to bootstrap a working registry. If you're new to the stack, skip ahead to the detailed walkthrough where every step is explained.

```bash
# Boot Minikube with the VirtualBox driver and give it a moment to settle
minikube start --driver=virtualbox

# Enable the ingress controller add-on
minikube addons enable ingress

# Mint TLS material for the ingress and create the secret
kubectl create secret tls registry-ingress \
  --key ./ingress-certs/registry-ingress.key \
  --cert ./ingress-certs/registry-ingress.crt

# Roll out the stack
kubectl apply -f redis/
kubectl apply -f docker-registry/
```

## Detailed Walkthrough

### Spin Up Minikube

To simplify the cluster bootstrapping process we rely on Minikube. Using the VirtualBox driver avoids the quirks that come with Docker Desktop networking on macOS.

```bash
# Download Minikube (macOS example)
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube

# Start Minikube and grab a coffee while it launches
minikube start --driver=virtualbox

# Confirm everything is alive
minikube kubectl -- get pods -A
```

Pro tip: add handy aliases to your shell profile.

```bash
alias kubectl="minikube kubectl --"
alias k="kubectl"
```

### Enable the Dashboard

The Minikube dashboard is great for sanity checks during the lab.

```bash
minikube dashboard --url
```

Keep the tunnel output handy; we'll need it to access LoadBalancer services shortly.

### Deploy the Registry

Let's bring the registry online.

```bash
kubectl apply -f docker-registry/deployment.yml
```

At this point, the deployment is running but we still need storage, access, and TLS.

### Expose the Registry Service

Open a new terminal and start the Minikube tunnel so the LoadBalancer service can obtain an external IP.

```bash
minikube tunnel
```

With the tunnel active you can reach the registry and even test a quick push (you'll hit TLS errors for now, but that's expected).

```bash
kubectl get svc -o wide
docker image tag ubuntu $(minikube ip):8080/myfirstimage
docker push $(minikube ip):8080/myfirstimage
```

### Persistent Volumes

A registry without durable storage is a fancy `/dev/null`. For the lab we stick to the simple `hostPath` persistent volume to keep the barrier to entry low.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: docker-registry-pv
  labels:
    type: local
    workload: docker-registry
spec:
  storageClassName: slow
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 10Gi
  hostPath:
    path: /data/docker-registry/
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: docker-registry-pvc
spec:
  storageClassName: slow
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  selector:
    matchLabels:
      workload: "docker-registry"
```

Apply the manifests and mount the PVC in the deployment to persist `/var/lib/registry`.

```bash
kubectl apply -f docker-registry/pv.yml
kubectl apply -f docker-registry/pvc.yml
kubectl apply -f docker-registry/deployment.yml
```

> 💡 **Scaling beyond the lab**
>
> * For multiple pods on a single node you can still use `ReadWriteOnce`, but shared storage becomes critical as soon as you scale across nodes.
> * A lightweight upgrade is an NFS server paired with a `ReadWriteMany` PVC. Create an NFS-backed `PersistentVolume`, point `spec.accessModes` to `ReadWriteMany`, and use a `StorageClass` that provisions dynamic NFS volumes. Every registry replica can then mount the same shared filesystem.
> * On managed clouds, consider CSI-backed filesystems (e.g., Amazon EFS, Azure Files, GCP Filestore) or object storage drivers like S3. They offer stronger durability guarantees and simplify multi-zone deployments.

### TLS Certificates

By default the registry listens on HTTP, which Docker clients dislike. Generate a self-signed cert and create the corresponding secrets.

```bash
# Create the certificate
openssl req -newkey rsa:4096 -nodes \
  -keyout ./certs/registry.key \
  -x509 -days 365 \
  -out ./certs/registry.crt

# Store the certs and basic auth data in Kubernetes
kubectl create secret generic registry-certs-keys \
  --from-file=./certs/registry.crt \
  --from-file=./certs/registry.key

# Create an htpasswd file for auth
docker run --rm --entrypoint htpasswd httpd:2 -Bbn duyuser password123456 > auth/htpasswd

kubectl create secret generic registry-htpasswd --from-file=./auth/htpasswd
```

Update the deployment to reference the new secrets and reload it.

### Ingress

Minikube's NGINX ingress controller brings everything together. Enable the add-on, apply the manifest, and point your local DNS at the exposed IP.

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx
kubectl apply -f docker-registry/ingress-registry.yaml
kubectl get ingress
```

Don't forget to map the host in `/etc/hosts` (replace `192.168.64.3` with `minikube ip`).

```
192.168.64.3 registry.duy.io
```

The default self-signed certificate ships with a generic CN (`ingress.local`). Replace it with the certificate you generated earlier.

```yaml
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - registry.duy.io
      secretName: registry-ingress
```

Finally, import the certificate into your OS trust store and mark the registry as insecure in Docker's daemon configuration if needed.

```json
{"insecure-registries" : ["registry.duy.io"]}
```

Now the push succeeds:

```bash
docker login -u duyuser -p password123456 registry.duy.io
docker push registry.duy.io/ubuntu:16.04
```

### Redis & Replication

Redis keeps the registry metadata in sync across replicas.

```bash
kubectl apply -f redis/
kubectl exec -it redis -- redis-cli
127.0.0.1:6379> CONFIG GET maxmemory
```

Important redis-backed registry settings:

* Share the same `http.secret` across pods.
* Switch the cache to Redis with `storage.cache.blobdescriptor: redis`.
* Point the registry config to the Redis service address.

After redeploying the registry with the updated configuration you should see keys and cache hits flowing through Redis, and the registry logs will reflect multi-pod activity.

### Retention Script

The Go helper under `retention-script/` prunes old tags so the registry doesn't balloon forever.

```bash
cd retention-script

go run main.go
```

To compile native binaries:

```bash
mkdir -p bin

# macOS
env GOOS=darwin GOARCH=amd64 go build -o ./bin/retention ./main.go

# Linux
env GOOS=linux GOARCH=amd64 go build -o ./bin/retention ./main.go
```

How it works:

1. Define how many recent tags to retain for each repository.
2. List all repositories and identify which ones match the rule set.
3. Fetch their tags and prune anything older than the allowed count.
4. Let the garbage collection CronJob remove orphaned blobs afterwards.

Future enhancements include reading the retention policy from JSON or ConfigMaps and running the script as a Kubernetes CronJob.

## Notable Issues

1. Minikube on macOS reports `127.0.0.1` for LoadBalancer services unless you use the VirtualBox driver. [GitHub issue #7344](https://github.com/kubernetes/minikube/issues/7344) has the gritty details.
2. The registry garbage-collection CronJob fails when the volume is empty because the directory structure is missing—push at least one image first.
3. Deleting by digest sometimes triggers `MANIFEST_UNKNOWN`; it's a known quirk in the `distribution` project.

## Further Improvements / TODOs

0. **Shared Storage via NFS (multi-pod ready):** Deploy an in-cluster NFS server (e.g., using the [nfs-subdir-external-provisioner](https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner)) or connect to an external NAS. Create a `StorageClass` that provisions `ReadWriteMany` volumes, then update the registry PVC to target that class. This unlocks horizontal pod scaling without fighting over locks and keeps layers consistent across nodes.
1. **Object Storage Backend:** Switch the registry storage driver to S3 (or compatible services like MinIO). This dramatically simplifies scaling and durability and reduces the need for local PVCs. Revisit the retention logic to work with bucket prefixes.
2. **P2P Layer Distribution:** Install [Dragonfly](https://github.com/dragonflyoss/Dragonfly2) as a DaemonSet to accelerate large rollouts by leveraging peer-to-peer transfers.
3. **Traffic Hardening:** Tighten ingress and registry ACLs so only internal networks (or authenticated users) can reach the service.
4. **Event-Driven Autoscaling:** Combine Prometheus metrics with [KEDA](https://keda.sh/) to autoscale the registry when push/pull traffic spikes.
5. **Token-Based Authentication:** Replace the htpasswd flow with a token service for better auditability and automation.
6. **Docker Hub Proxy Cache:** Enable the proxy mode to mirror upstream images locally, side-stepping Docker Hub rate limits.
7. **Resource Governance:** Review requests/limits and carve the registry into a dedicated namespace.
8. **Security Hardening:** Add PodSecurityStandards, image scanning, and network policies.
9. **Harbor Exploration:** Evaluate Harbor if you need features like scanning, replication, and richer RBAC. It’s heavier but feature-rich.
10. **Helm-ify the Stack:** Ship everything as a Helm chart for repeatable installs and configuration templating.
11. **Automated Certificate Management:** Integrate [cert-manager](https://cert-manager.io/) to mint and rotate TLS certs automatically.

## References

* https://docs.docker.com/registry/
* https://docs.docker.com/registry/storage-drivers/
* https://hub.docker.com/_/registry
* https://docs.docker.com/registry/garbage-collection/
* https://github.com/marketplace/actions/yamllint-github-action
* https://kubernetes.github.io/ingress-nginx/examples/docker-registry/
* https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/
* https://github.com/distribution/distribution/issues/1566
* https://betterprogramming.pub/cleanup-your-docker-registry-ef0527673e3a
* https://github.com/distribution/distribution/issues/1755
