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



Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

choco --version