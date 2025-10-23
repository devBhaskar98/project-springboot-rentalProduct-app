### Start minikube 
```
minikube start --driver=docker
```

### verify minikube run
```
minikube status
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
kubectl logs -f rental-product-service-7f5fb4b6bb-d9jd4
```

### SVC - Verify

This command will:
- Find your service
- Open your default browser to the correct URL (something like http://127.0.0.1:XXXXX)
- Automatically forward traffic from your host to the pod
```
minikube service rental-product-service
```




### Connect to DB from Localhost

The db is in K8 cluster to access from localhost, need to forward the port
XX
```
kubectl port-forward svc/postgres 5433:5432
```

In case timezone issue
```
kubectl exec -it postgres-66fc974bc6-rn757 -- psql -U postgres -d rental_product -c "SHOW TIMEZONE;"
```

