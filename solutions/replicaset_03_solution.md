## ReplicaSet 03 - Solução

1. Crie um ReplicaSet com 2 réplicas. Certifique-se de que o rótulo usado para o seletor e nos Pods seja "type=web"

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

3. Liste os Pods em execução e salve a saída em algum lugar

```
kubectl get po > running_pods.txt
```

4. Remova o rótulo (type=web) de um dos Pods criados pelo ReplicaSet

```
kubectl label pod <POD_NAME> type-
```

5. Liste os Pods em execução. Há mais Pods em execução após remover o rótulo? Por quê?

```
Sim, há um Pod adicional em execução porque, uma vez que o rótulo (usado como seletor de correspondência) foi removido, o Pod tornou-se independente, o que significa que não é mais controlado pelo ReplicaSet e o ReplicaSet estava com falta de réplicas com base em sua definição, então ele criou um novo Pod.

```

6. Verifique se o ReplicaSet realmente criou um novo Pod

```
kubectl describe rs web
```
