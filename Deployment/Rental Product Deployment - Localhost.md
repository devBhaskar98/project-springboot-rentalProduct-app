### Start minikube 
```
$minikube start --driver=virtualbox
```

### verify minikube run
```
$minikube status
```


# DEPLOYMENT



### Create a Docker Hub Secret
```
kubectl create secret docker-registry regcred --docker-server=https://index.docker.io/v1/ --docker-username=devbhaskar --docker-password=YOUR_DOCKERHUB_TOKEN --docker-email=officialbhaskar@outlook.com
```

view the secrets

```
kubectl get secret regcred --output="jsonpath={.data.\.dockerconfigjson}" | % { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```

### Deploy Postgres to minikube

```
kubectl apply -f postgres-deployment.yaml
kubectl apply -f postgres-service.yaml
```



### Deploy Rental Product to minikube

Apply the yaml to minikube

```
kubectl apply -f rentalproduct-deployment.yaml
kubectl apply -f rentalproduct-service.yaml
```

#### View Logs of Rental Product

```
kubectl logs -f rental-product-service-75bd7b57d6-nv9fr
```




### Verify

the svc is exposed in kubernetes pod

Let’s break this down:
```
rental-product-service   NodePort    10.107.69.48   <none>   8080:30080/TCP
```
- Inside the pod: Spring Boot is running on port 8080
- Kubernetes Service maps 8080 → NodePort 30080
- NodePort means you can access it on any Kubernetes node’s IP:30080


With Minikube, the node is running inside a VM or container, not directly your Windows host.
So localhost:30080 won’t work.
```
minikube service rental-product-service --url
```


### Connect to DB from Localhost

The db is in K8 cluster to access from localhost, need to forward the port

```
kubectl port-forward svc/postgres 5433:5432
```

In case timezone issue
```
kubectl exec -it postgres-d8fb5c647-qrd4m -- psql -U postgres -d rental_product -c "SHOW TIMEZONE;"
```

