## ReplicaSet 02 - Solução

1. Crie um ReplicaSet com 2 réplicas. O aplicativo pode ser qualquer coisa.

```
cat >> rs.yaml <<EOL
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web
  labels:
    app: somewebapp
    type: web
spec:
  replicas: 2
  selector:
    matchLabels:
      type: web
  template:
    metadata:
      labels:
        type: web
    spec:
      containers:
      - name: httpd
        image: registry.redhat.io/rhscl/httpd-24-rhel7
EOL

kubectl apply -f rs.yaml
```

2. Verifique se um ReplicaSet foi criado e se existem 2 réplicas

```
kubectl get rs
# OR a more specific way: kubectl get -f rs.yaml
```

3. Remova o ReplicaSet, mas NÃO os pods que ele criou

```
kubectl delete -f rs.yaml --cascade=orphan
```

4. Verifique se você excluiu o ReplicaSet, mas os Pods ainda estão em execução

```
kubectl get rs # no replicas
kubectl get po # Pods still running
```

5. Crie novamente o mesmo ReplicaSet, sem alterar nada

```
kubectl apply -f rs.yaml
```

6. Verifique se o ReplicaSet usou os Pods existentes e não criou novos Pods

```
kubectl describe rs web  # You should see there are no new events and if you list the pods with 'kubectl get po -f rs.yaml` you'll see they have the same names
```
