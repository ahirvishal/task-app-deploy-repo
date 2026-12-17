# Kubernetes deployment demo

Kubernetes manifests for the small Flask app in [task-app-source-repo](https://github.com/ahirvishal/task-app-source-repo). This is a basic deployment example, with one replica and a NodePort Service.

## What is included

- `deployment.yaml` runs one container using `vishalahir/flask-app:latest` on port 5000.
- `service.yaml` selects the app label and maps Service port 80 to container port 5000 through a NodePort.

## Try it on a test cluster

```bash
kubectl apply -f deployment.yaml -f service.yaml
kubectl get deployment flask-app
kubectl get service flask-app-service
kubectl port-forward service/flask-app-service 8080:80
```

Then visit `http://localhost:8080/`. The image must be available to your cluster.

This example uses a mutable `latest` image tag and does not define resource limits or probes. Add those controls and validate the manifests for your environment before using them beyond a demo.
