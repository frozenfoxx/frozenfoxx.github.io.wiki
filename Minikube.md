# Commands
* __Set Docker environment:__ `eval $(minikube docker-env)`
* __Show cluster IP:__ `minikube ip`
* __Show cluster service URL:__  `minikube service [service name] --url`
 * __Note:__ service name can be retrieved from Kubernetes with `kubectl get services`.
* __Start Kubernetes cluster:__ `minikube start`
* __Stop Kubernetes cluster:__ `minikube stop`