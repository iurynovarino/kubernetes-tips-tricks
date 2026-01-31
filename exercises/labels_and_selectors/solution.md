# Rótulos e Seletores 101

## Objetivos

1. Como listar todos os Pods com o rótulo "app=web"?

2. Como listar todos os objetos com o rótulo "env=staging"?

3. Como listar todos os deployments de "env=prod" e "type=web"?

## Solução

`k get po -l app=web`
`k get all -l env=staging`
`k get deploy -l env=prod,type=web`