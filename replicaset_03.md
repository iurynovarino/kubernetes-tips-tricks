## ReplicaSet 103

#### Objetivo

Aprender como os ReplicaSets utilizam rótulos

#### Instruções

1. Crie um ReplicaSet com 2 réplicas. Certifique-se de que o rótulo usado no seletor e nos Pods seja "type=web".
2. Verifique se um ReplicaSet foi criado e se existem 2 réplicas.
3. Liste os Pods em execução.
4. Remova o rótulo (type=web) de um dos Pods criados pelo ReplicaSet.
5. Liste os Pods em execução. Há mais Pods em execução após a remoção do rótulo? Por quê?

6. Verifique se o ReplicaSet realmente criou um novo Pod.
