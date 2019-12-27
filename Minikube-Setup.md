[Minikube](https://github.com/kubernetes/minikube) is a tool that allows you to locally run a Kubernetes cluster. These directions are edited down from [this](https://medium.com/@claudiopro/getting-started-with-kubernetes-via-minikube-ada8c7a29620) fantastic blog post.

# Requirements
* A supported system, assumed OS X for this guide but both OS X and Linux are supported.

# Installation of Minikube
* `curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.12.0/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/`
  * __Alternatively:__ `brew cask install minikube`
* `curl -Lo kubectl http://storage.googleapis.com/kubernetes-release/release/v1.3.0/bin/darwin/amd64/kubectl && chmod +x kubectl && sudo mv kubectl /usr/local/bin/`
  * __Alternatively:__ `brew install kubernetes-cli`
* `minikube start`
  * __VMware Fusion:__ `minikube start --vm-driver=vmwarefusion
* `kubectl get pods --all-namespaces`
* `kubectl get nodes`

# Installation of `hello-minikube-pod`
* `kubectl run hello-minikube --image=gcr.io/google_containers/echoserver:1.4 --port=8080`
* `kubectl get pods`
* `kubectl get deployments`
* `kubectl expose deployment hello-minikube --type=LoadBalancer`
* `kubectl get services`
* `minikube service hello-minikube --url`
* `curl $(minikube service hello-minikube --url)`
 * __Notes:__ to verify the IP of the minikube VM you can use `minikube ip` or naturally `ifconfig`.

# Removal of `hello-minikube-pod`
* `kubectl delete service,deployment hello-minikube`
* `kubectl get pods`
* `kubectl get services`

# Build and install a node service with Docker
* `mkdir hello-node && cd hello-node && touch Dockerfile server.js`
* _server.js_

```
var http = require('http');
var handleRequest = function(request, response) {
  response.writeHead(200);
  response.end('Hello World!');
};
var helloServer = http.createServer(handleRequest);
helloServer.listen(8080);
```

* _Dockerfile_

```
FROM node:4.4
EXPOSE 8080
COPY server.js .
CMD node server.js
```

* Set Docker environment for minikube: `eval $(minikube docker-env)`
* Build: `docker build -t hello-node:v1 .`
* Check: `docker images`
* Deploy: `kubectl run hello-node --image=hello-node:v1 --port=8080`
* `kubectl get pods`
* `kubectl get deployments`
* Create the service: `kubectl expose deployment hello-node --type=LoadBalancer`
* Access: `curl $(minikube service hello-node --url)`

# Cleanup
* `kubectl delete service,deployment hello-node`
* `minikube stop`