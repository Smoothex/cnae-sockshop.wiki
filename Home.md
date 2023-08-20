This project focuses on optimizing the performance and enabling elastic scalability for the SockShop application based on different workload scenarios. The primary objective is to identify performance bottlenecks, refactor the application to improve performance, and establish mechanisms for dynamic workload management.

# Architecture overview
SockShop is a sample e-commerce application that serves as a reference implementation for microservices architecture and cloud-native development. It provides an interactive platform for users to browse and purchase various types of socks. SockShop showcases best practices for building scalable, resilient, and containerized applications while demonstrating the use of different technologies and frameworks.

Here is an overview of how the application is built and how different microservices interact with each other:

![image](https://github.com/Smoothex/cnae-sockshop/assets/79105432/21d726b8-577a-427f-a9ab-2130ae5a9d44)

# Deployment (k8s)
Navigate to the _microservices-demo/deploy/kubernetes_ folder from the terminal and run

```
kubectl apply -f complete-demo.yaml
```

This will start all the services.

# Monitoring
### WeaveScope
To set up WeaveScope with Kubernetes, follow [this guide](https://github.com/weaveworks/scope/blob/master/site/installing.md#k8s).
Run the following command to deploy the Scope app:
```
kubectl apply -f https://github.com/weaveworks/scope/releases/download/v1.13.2/k8s-scope.yaml
```

Make WeaveScope is accessible from the browser. This command establishes a network tunnel between the local port 4040 and a specific pod in the _weave_ namespace of the Kubernetes cluster. The pod is selected based on the label weave-scope-component=app. Once the command is executed, any traffic sent to the local port 4040 will be forwarded to the specified pod, allowing you to access services or resources running in that pod through your local machine.
```
kubectl port-forward -n weave "$(kubectl get -n weave pod --selector=weave-scope-component=app -o jsonpath='{.items..metadata.name}')" 4040
```
WeaveScope is now available at https://localhost:4040.

This is what the WeaveScope interface looks like. It shows the interactions between the services and can also measure CPU and memory usage.

![WhatsApp Image 2023-06-09 at 16 49 16](https://github.com/Smoothex/cnae-sockshop/assets/79105432/6215dbf1-3de4-4f5a-9df4-5e161d08983e)


### Prometheus and Grafana
As you can see, there is also a Prometheus node, which is connected to all services and scrapes metrics. These are then transferred to Grafana.

For the deployment of Prometheus and Grafana with Kubernetes, refer to [this documentation](https://github.com/Smoothex/cnae-sockshop/blob/main/microservices-demo/deploy/kubernetes/manifests-monitoring/README.md).

Once Grafana is set up and the command `kubectl apply -f 23-grafana-import-dash-batch.yaml` is executed, 4 dashboards are imported in Grafana. This is what one of them looks like:

![WhatsApp Image 2023-06-16 at 17 54 55](https://github.com/Smoothex/cnae-sockshop/assets/79105432/cfed4013-a342-4eeb-ae04-0a98aa68c101)

### Kubernetes Metrics Server
The Kubernetes Metrics Server can be deployed as an additional pod that monitors the rest of the pods by scraping their kubelets. The metrics server is also an important source of system information, because it used by the k8s Horizontal Pod Autoscaler (HPA). The HPA bases its decision to scale up or down on the monitoring the Metrics Server provides.

To spin up the Metrics Server, simply follow [this guide](https://github.com/Smoothex/cnae-sockshop/tree/main/microservices-demo/metrics-server).

When the Metrics Server is active, it gathers data from the pods:

![WhatsApp Image 2023-06-22 at 15 05 15](https://github.com/Smoothex/cnae-sockshop/assets/79105432/4583363b-610c-47f1-8025-3c0cb163bba2)

### Kubernetes Dashboard
After the Metrics Server is set up, the data it generates can be displayed in Kubernetes Dashboard - a web-based graphical user interface (GUI) that provides a visual representation of a Kubernetes cluster. It allows users to manage, monitor, and troubleshoot their applications and resources running on a Kubernetes cluster through an intuitive web interface. It's important to note that this UI can only be used with an actively running Metrics Server. Otherwise, Dashboard cannot receive the metrics.

For setting up the Kubernetes Dashboard, refer to [this guide](https://github.com/Smoothex/cnae-sockshop/tree/main/microservices-demo/kubernetes-dashboard).

# Load test

For running the load test with Locust, take a look at [this guide](https://github.com/Smoothex/cnae-sockshop/tree/main/load-test). The command simply needs to be run from the _cnae-sockshop/load-test_ folder. This is what the output looks like:

![WhatsApp Image 2023-06-14 at 13 41 53](https://github.com/Smoothex/cnae-sockshop/assets/79105432/9e475347-3d9a-4565-9866-ef3a7c5e460b)

### Troubleshooting
One of the errors we encountered said _Error: POST /orders: HTTPError(406 Client Error: Not Acceptable for url: /orders)_.

This refers to an error that occurs, when trying to place the order to the `/orders` endpoint. We encountered the error, while repetitively running the load test with the standard SockShop credentials, meaning from one account. This kept adding items to the cart. SockShop has a built-in max limit of the order's value and that is $100. So make sure you clear your cart of all the items, before running the test again. However, the current version of the load test creates a new user each run, so you shouldn't encounter this error.

* which tool was used in test scenario by Kalin, Georgi K. and Momchil
