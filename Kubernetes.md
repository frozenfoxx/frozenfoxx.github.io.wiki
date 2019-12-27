[Kubernetes](http://kubernetes.io/) is a container orchestration tool developed by Google.  It is quite flexible and allows for scaling all sorts of environments.  Many commands are more completely explained in the [cheat sheet](https://kubernetes.io/docs/user-guide/kubectl-cheatsheet/). While not strictly required it's highly recommended to use [kube-prompt](https://github.com/c-bata/kube-prompt) over regular `kubectl` to interact with the cluster.

# Table of Contents
* [Components](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#components)
  * [Pod](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#pod)
  * [Networking](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#networking)
  * [Service](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#service)
* [Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#operations)
  * [Primary Commands](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#primary-commands)
  * [Configuration](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#configuration)
  * [Deployment](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#deployment)
  * [Information](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#information)
  * [Scale Pods](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#scale-pods)
  * [Update a Container](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#update-a-container)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#procedures)
  * [Change Cluster IP Range](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#change-cluster-ip-range)
  * [Deploy a Containerized Service](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#deploy-a-containerized-service)
  * [One Shots](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#one-shots)
  * [Restart Master Services](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#restart-master-services)
  * [Update a Deployment](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#update-a-container)
* [API](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#api)
* [Troubleshooting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#troubleshooting)
  * [Node is NotReady](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Kubernetes#node-is-notready)

# Components

## Pod
"A pod (as in a pod of whales or pea pod) is a group of one or more containers (such as Docker containers), the shared storage for those containers, and options about how to run the containers. Pods are always co-located and co-scheduled, and run in a shared context. A pod models an application-specific “logical host” - it contains one or more application containers which are relatively tightly coupled — in a pre-container world, they would have executed on the same physical or virtual machine." -Kubernetes documentation.

Full guide: [http://kubernetes.io/docs/user-guide/pods/](http://kubernetes.io/docs/user-guide/pods/)

## Networking
There are numerous sockets that need to be made from master to worker nodes for a functional cluster.  Extended documentation can be found [here](https://coreos.com/kubernetes/docs/latest/kubernetes-networking.html).

## Service
"A Kubernetes Service is an abstraction which defines a logical set of Pods and a policy by which to access them - sometimes called a micro-service.  The set of Pods targeted by a Service is (usually) determined by a Label Selector (see below for why you might want a Service without a selector)."

## etcd
etcd is used to share configuration with the cluster. The default location on a master for this directory structure is `/var/lib/etcd` and should be backed up regularly.

# Operations

## Primary Commands
* `create`
* `delete`
* `describe`
* `exec`
* `explain`
* `get`
* `rollout`
* `run`
* `scale`

## Configuration
* __Set basic auth user credentials:__  `kubectl config set-credentials [user] --username [user] --password [password]`
* __Use an alternate context:__ `kubectl --context=[context] [...]`
* __Add a label to a pod:__ `kubectl label pods [pod name] '[tag]=[value]'`

## Deployment
* __Create a namespace:__ `kubectl create namespace [name]`
* __Deploy a container:__ `kubectl run [deployment name] --image=[url]/[name]:[label] --namespace=[namespace]`
* __Deploy from manifest:__ `kubectl create -f [URL to file]`
* __Destroy a deployment:__ `kubectl delete deployment [service name]`
* __Destroy a service:__  `kubectl delete service [service name]`
* __Expose a deployment to the network:__ `kubectl expose deployment [deployment name] --type=[LoadBalancer|NodePort]`
  * __Note:__ in a Minikube setup the `LoadBalancer` type must be substituted with `NodePort` due to feature differences.
* __Expose a pod to the network:__ `kubectl expose pod [pod name] --type=[LoadBalancer|NodePort] --port=[port] --name=[service name] --namespace=[namespace]`
* __Update a container for a deployment:__ `kubectl set image deployment/[name] [name]=[URL for docker repo]/[container]:[new tag] --namespace=[namespace]`

## Information
* __Describe a pod:__ `kubectl describe pod [name] --namespace=[namespace]`
* __Describe a node:__ `kubectl describe nodes [name]`
* __List all deployments:__ `kubectl get deployments --all-namespaces`
* __List all namespaces:__ `kubectl get namespace`
* __List all nodes:__ `kubectl get nodes`
* __List all pods:__ `kubectl get pods --all-namespaces`
* __List all replication controllers:__ `kubectl get rc --all-namespaces`
* __List secrets:__ `kubectl get secrets`
* __List all services:__ `kubectl get services --all-namespaces`
* __Search pods by labels:__ `kubectl get pods -l "app=[applabel],[tag]=[value]"`

# Procedures

## Change Cluster IP Range
Open and adjust the `/etc/kubernetes/apiserver` configuration file's `KUBE_SERVICE_ADDRESSES=` value.  Restart all Kubernetes services on the master:

```
for SERVICES in etcd kube-apiserver kube-controller-manager kube-scheduler; do
    systemctl restart $SERVICES
    systemctl enable $SERVICES
    systemctl status $SERVICES
done
```

Remove ALL services and deployments.  You can discover and delete them like this:

```
kubectl get services --all-namespaces
kubectl get deployments --all-namespaces
kubectl delete service,deployment [name from above]
```

You'll also need to delete and recreate the default Kubernetes service due to a bug.  A new one will be created automatically.

```
kubectl delete service kubernetes
```

### Deploy a Containerized Service
The typical method of deployment involves a manifest as described above in the Deployments section.  Naturally there are many, __many__ ways to deploy a service but the following commands encapsulate basic deployment and exposure without a manifest.

```
kubectl run [deployment name] --image=[url]/[name]:[label] --namespace=[namespace]
kubectl expose pod [pod name] --type=[LoadBalancer|NodePort] --port=[port] --name=[service name] --namespace=[namespace]
```

## One Shots
* __Execute a shell in a container:__ `kubectl exec [pod name] --stdin --tty -c [container] /bin/bash`
* __Execute a shell in a pod:__ `kubectl exec -it [pod name] --namespace=[namespace] /bin/bash`
* __Forward a port for a pod:__ `kubectl port-forward [pod name] 10081:81`
* __Reset a cluster (kubeadm):__ `kubeadm reset`
* __Reset a cluster's etcd (etcdctl):__ `etcdctl del "" --prefix`

## Restart Master Services

```
for SERVICES in etcd kube-apiserver kube-controller-manager kube-scheduler; do
    systemctl restart $SERVICES
    systemctl enable $SERVICES
    systemctl status $SERVICES
done
```

## Scale Pods
Scaling pods in Kubernetes is very easy.  To have it create more or less replicas of a given deployment specify the number of desired replicas in the `scale` command.

```
kubectl scale --replicas [number of replicas] deployment/[deployment name] --namespace=[namespace]
```

## Update a Deployment
Rolling out a new container in a deployment is fairly straightforward.  The rollout strategy is set in the `deployment` and when the image for a container is updated Kubernetes will proceed according to that strategy.

```
kubectl describe deployment [name]
kubectl set image deployment/[name] [name]=[URL for container repo]/[container name]:[new tag] --namespace=[namespace]
kubectl rollout status deployment/[deployment name] --namespace=[namespace]
```

In the event it doesn't go well and needs to be rolled back, use the rollout command:

```
kubectl rollout --namespace=[namespace] undo deployment/[name]
```

Optionally it can also do specific revisions.  To go back to the original deployment:

```
kubectl rollout --namespace=[namespace] undo deployment/[name] --to-revision=1
```

# API
Assuming you're using [kube-apiserver](https://kubernetes.io/docs/admin/kube-apiserver/) you can access many Kubernetes functions via its API.  Generally the URL to access it is similar to `api.cluster.domain.tld` but your installation will vary.  Depending on your authentication needs you may need to supply `-H "Authorization: Bearer [Token]"` or `-u` (Basic Auth) to cURL.

* __List endpoints (legacy):__ `curl -sk -X GET https://[api url]/api/v1/`
* __List endpoints (extensions):__ `curl -sk -X GET https://[api url]/apis/extensions/v1beta1/`
* __Create Deployment and pod:__ `curl -sku USERNAME:PASSWORD https://[api url]/apis/extensions/v1beta1/namespaces/[namespace]/deployments -XPOST -H 'Content-Type: application/json' -d@deployment-file.json`

# Troubleshooting

## Node is NotReady
Likely the node is being blocked by a firewall from connecting to the master.  Find the master's listening port (usually 8080 TCP) and add a permissive firewall rule.

```
iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
```
