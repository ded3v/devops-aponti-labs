# DevOps · FAP Labs

Laboratórios de André Chagas Assis Costa desenvolvidos durante a formação **FAP DevOps — Turma 5**.

Meu caderno de práticas de DevOps: exercícios realizados ao longo da formação, organizados por tema. Cada laboratório tem instruções próprias; quando a atividade foi baseada em material do professor ou desenvolvida em equipe, os créditos estão no README correspondente.

## Laboratórios

| Área | Laboratório | O que foi praticado |
| --- | --- | --- |
| Git | [Primeiros comandos](git/primeiros-comandos/) | Inicialização, staging, commit, branch e remote |
| Git | [Boas práticas](git/boas-praticas/) | Colaboração, documentação e templates de issues e PRs |
| Docker | [Servidor HTTP Node.js](docker/node-http/) | Dockerfile, imagem, portas e volume |
| Vagrant | [Apache em Ubuntu](vagrant/apache/) | VM com VirtualBox, provisionamento Shell e porta encaminhada |
| Terraform | [AWS S3](terraform/aws-s3/) | Provider, resource, variáveis, data sources e outputs |
| Terraform | [Google Cloud Storage](terraform/gcp-storage/) | Bucket, validação de variáveis e consulta de recursos |
| Kubernetes | [Arquitetura, Pod e Service](arquitetura_kubernetes/) | Diagrama, Minikube, Pod, Service e imagem própria (atividade em dupla) |
| CI e segurança | [GitHub Secrets](github-secrets-demo/) | Injeção de variáveis pelo workflow sem exibir o valor secreto |
| Containers e segurança | [Hardening de containers](hardening-container/) | Execução sem root, limites, healthchecks e banco sem portas públicas |

## Começar

```bash
git clone https://github.com/ded3v/devops-aponti-labs.git
cd devops-aponti-labs
```

Escolha um laboratório e siga o README da pasta. Os ambientes são independentes; não há comando único para iniciar todos.

## Projetos independentes

- [Improve_ME](https://github.com/ded3v/Improve_ME): simulação corporativa gamificada, com desafios e verificações técnicas.
- [Docker + Vagrant + Ansible + Testinfra](https://github.com/ded3v/docker-vagrant-testinfra): provisionamento e verificação de infraestrutura.
- [Grafana Lab](https://github.com/ded3v/grafana_lab): logs de uma aplicação com Alloy, Loki e Grafana.
- [Cloud-init Lab](https://github.com/ded3v/cloud-init_lab): preparação automatizada de uma VM Ubuntu.
- [Arquitetura cloud segura](https://github.com/ded3v/arquitetura-cloud-segura): estudo de desenho e justificativa de arquitetura AWS.
- [Vagrant + Jenkins](https://github.com/ded3v/vagrant-jenkins-cicd): duas VMs, testes e transferência por SCP.
- [CI Node.js](https://github.com/ded3v/jenkins-nodejs-ci): Jenkins e GitHub Actions.
- [Password Analyzer](https://github.com/ded3v/password-analyzer): Python e testes unitários.
- [Automação da turma](https://github.com/ded3v/aponti-fap-devops-turma5-2026): contribuição colaborativa.

## Origem e histórico

Consulte [ORIGENS.md](ORIGENS.md) para ver os repositórios e as árvores usadas na consolidação. Esta importação preserva os arquivos do estado consultado; o histórico de commits continua nos repositórios originais.

Quando disponível, o README anterior está em `README-original.md`. Os templates do guia de GitHub ficam dentro do laboratório correspondente, como material de estudo.

## Autoria

André Chagas Assis Costa — Recife/PE. Os créditos de atividades em grupo permanecem nos documentos originais.
