## "Matando" Contêineres - Solução

1. Execute o Pod com um serviço web (ex.: httpd) - `kubectl run web --image registry.redhat.io/rhscl/httpd-24-rhel7`
2. Verifique se o serviço web está em execução com o comando `ps` - `kubectl exec web -- ps`
3. Verifique quantas reinicializações o pod realizou - `kubectl get po web`
4. Mate o processo do serviço web - `kubectl exec web -- kill 1`
5. Verifique quantas reinicializações o pod realizou - `kubectl get po web`
6. Verifique novamente se o serviço web está em execução - `kubectl exec web -- ps`

## Após concluir o exercício

* Por que a contagem de "REINÍCIOS" aumentou? - `O Kubernetes reiniciou o Pod porque matamos o processo e o contêiner não estava funcionando corretamente.`