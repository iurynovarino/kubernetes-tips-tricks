# Seletores de Nós

## Objetivos

1. Aplicar o rótulo "hw=max" em um dos nós do seu cluster
2. Criar e executar um Pod chamado `some-pod` com a imagem `redis` e configurá-lo para usar o seletor `hw=max`
3. Explicar por que os seletores de nós podem ser limitados

## Solução

Clique [aqui](solution.md) para visualizar a solução

1. `kubectl label nodes some-node hw=max`
2.

```
kubectl run some-pod --image=redis --dry-run=client -o yaml > pod.yaml

vi pod.yaml

spec:

nodeSelector:

hw: max

kubectl apply -f pod.yaml
```

3. Suponha que você queira executar seu Pod em todos os nós com `hw` definido como max ou min, em vez de apenas max. Isso não é possível com seletores de nó, que são bastante simplificados, e é aí que você pode querer considerar a "afinidade de nó".