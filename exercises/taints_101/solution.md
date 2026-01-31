# Introdução a taints

## Objetivos

1. Verificar se um dos nós do cluster possui taints (não importa qual nó)
2. Criar um taint em um dos nós do cluster com a chave "app", o valor "web" e o efeito "NoSchedule"

1. Explicar exatamente o que ele faz
2. Verificar se foi aplicado

## Solução

1. `kubectl describe no minikube | grep -i taints`
2. `kubectl taint node minikube app=web:NoSchedule`

1. Qualquer recurso com a chave "app=web" não será agendado no nó `minikube`

2. `kubectl describe no minikube | grep -i taints`
3.

```
kubectl run some-pod --image=redis
kubectl edit po some-pod
```

```

- effect: NoSchedule

key: app

operator: Equal

value: web
```

Salve e saia. O Pod deverá estar em execução.