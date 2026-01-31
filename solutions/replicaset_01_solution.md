## ReplicaSet 01 - Solution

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

2. Verifique se um ReplicaSet foi criado e se existem 2 réplicas.

```
kubectl get rs
# OR a more specific way: kubectl get -f rs.yaml
```

3. Exclua um dos Pods criados pelo ReplicaSet.

```
kubectl delete po <POD_NAME>
```

4. Se você listar todos os Pods agora, o que você verá?

```
The same number of Pods. Since we defined 2 replicas, the ReplicaSet will make sure to create another Pod that will replace the one you've deleted.
```

5. Remova o ReplicaSet que você criou.

```
kubectl delete -f rs.yaml
```

6. Verifique se você excluiu o ReplicaSet.

```
kubectl get rs
# OR a more specific way: kubectl get -f rs.yaml
```
