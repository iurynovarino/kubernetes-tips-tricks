# Kustomize - Rótulos Comuns

## Requisitos

1. Cluster Kubernetes em execução
2. Kubctl versão 1.14 ou superior

## Objetivos

No diretório atual, existe um aplicativo composto por um Deployment e um Service.

1. Crie um arquivo kustomization.yml que adicione o rótulo "team-name: aces" tanto ao Service quanto ao Deployment.
2. Execute um comando kustomize que gere os arquivos k8s personalizados com o rótulo anexado.

## Solução

1. Adicione o seguinte ao arquivo kustomization.yml no diretório someApp:

```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

commonLabels:

team-name: aces

resources:

- service.yml

- deployment.yml
```

2. Execute `kubectl apply -k someApp`
