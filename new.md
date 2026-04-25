minikube start
mkdir k8s && cd k8s


kubectl create deployment myapp --image=nginx:latest
kubectl get deployments
kubectl get pods


kubectl scale deployment myapp --replicas=3
kubectl get pods

kubectl scale deployment myapp --replicas=1

kubectl expose deployment myapp --port=80 --type=NodePort
kubectl get services
kubectl describe pod <pod-name>
kubectl logs <pod-name>

kubectl delete deployment myapp
kubectl delete service myapp


kubectl apply -f deployment.yaml
kubectl get all