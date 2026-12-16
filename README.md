# Matheus Freire

**Desenvolvedor Backend** com foco em Python, FastAPI e bancos de dados relacionais. Desenvolvo APIs e integrações para processos críticos de negócio e atuo na infraestrutura AWS que sustenta essas aplicações.

<a href="https://www.credly.com/badges/19345c68-45b8-4f0f-ac74-972872d1b79d/public_url"><img src="https://images.credly.com/size/340x340/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" width="96" height="96" align="left" alt="Selo oficial da certificação AWS Certified Cloud Practitioner"></a>

**AWS Certified Cloud Practitioner**  
[Verificar credencial no Credly](https://www.credly.com/badges/19345c68-45b8-4f0f-ac74-972872d1b79d/public_url)

[LinkedIn](https://www.linkedin.com/in/matheusfreiredev/) · [Portfólio](https://portfolio-matheus-freire.vercel.app/) · [E-mail](mailto:matheus.tecnodev@gmail.com)

<br clear="left">

## Projetos em destaque

### [Relay](https://github.com/Matheus-TecDev/Relay) · Processamento assíncrono de eventos

- **Entrega confiável:** o padrão Transactional Outbox registra os eventos e a intenção de publicá-los na mesma transação. Consumidores idempotentes, retentativas e reprocessamento da fila de mensagens mortas (DLQ) tratam falhas sem pressupor entrega exactly-once.
- **Observabilidade:** métricas, logs e traces ajudam no troubleshooting de tarefas que falharam.

**Stack:** FastAPI, PostgreSQL, RabbitMQ, Redis, Docker Compose, OpenTelemetry, Prometheus, Grafana, Loki, Tempo. [Execuções de CI](https://github.com/Matheus-TecDev/Relay/actions)

### [Sentinel](https://github.com/Matheus-TecDev/Sentinel) · Monitoramento de serviços e gestão de incidentes

- **Monitoramento:** verificações HTTP agendadas abrem e encerram incidentes automaticamente.
- **Consistência:** os resultados das verificações e as transições dos incidentes são registrados na mesma transação. Uma restrição no PostgreSQL impede incidentes abertos duplicados, e as notificações são enviadas após o commit.

**Stack:** FastAPI, PostgreSQL, React, Docker Compose, Prometheus, Grafana, Loki. [Execuções de CI](https://github.com/Matheus-TecDev/Sentinel/actions)

### [Platform Workflows](https://github.com/Matheus-TecDev/platform-workflows) · CI/CD reutilizável

- **Entrega:** workflows versionados do GitHub Actions padronizam testes, verificações de segurança e a publicação de imagens Docker no GHCR para projetos Python e React, com referências imutáveis às imagens.
- **Uso atual:** o Sentinel usa esses workflows para CI e publicação de imagens. O deploy fica fora do escopo atual.

**Stack:** GitHub Actions, Docker, GHCR, Trivy, Gitleaks.

### [TicketOps](https://github.com/Matheus-TecDev/TicketOps) · Service desk e trilha de auditoria

- **Fluxo de trabalho:** solicitações de suporte viram chamados com responsável e status definidos.
- **Acesso e rastreabilidade:** controle de acesso por papéis (RBAC), permissões para anexos e trilha de auditoria indicam quem pode acessar cada chamado e o que foi alterado.

**Stack:** FastAPI, SQLAlchemy, Alembic, PostgreSQL, React, Docker Compose, Pytest. [Execuções de CI](https://github.com/Matheus-TecDev/TicketOps/actions)

### [Portfólio profissional](https://github.com/Matheus-TecDev/portfolio-matheus-freire) · Projetos de engenharia em detalhes

Arquitetura, capturas de tela e evidências de implementação, em português e inglês, com temas claro e escuro.

**Stack:** React, TypeScript, Vite. [Ver site](https://portfolio-matheus-freire.vercel.app/)

### [AWS Hybrid Architecture in Practice](https://github.com/Matheus-TecDev/aws-hybrid-architecture-in-practice) · Estudo de caso de arquitetura

Estudo de caso em formato de documentação, sem dados sensíveis, sobre segmentação de rede, proxy reverso, workloads privados e integração com sistemas legados. O material explica os trade-offs das decisões de arquitetura, sem incluir um ambiente pronto para deploy.

**Temas:** <img alt="Amazon VPC" title="Amazon VPC" width="26" height="26" align="middle" src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v23.1/dist/NetworkingContentDelivery/VirtualPrivateCloud.png"> <img alt="Amazon EC2" title="Amazon EC2" width="26" height="26" align="middle" src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v23.1/dist/Compute/EC2.png"> <img alt="Amazon Route 53" title="Amazon Route 53" width="26" height="26" align="middle" src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v23.1/dist/NetworkingContentDelivery/Route53.png"> AWS VPC, EC2, Route 53, Nginx, Linux, Docker.

> Relay, Sentinel e TicketOps são projetos pessoais, com validação local ou em CI.

## Ferramentas e tecnologias

| Área | Ícones | Tecnologias usadas no trabalho ou no portfólio |
| --- | --- | --- |
| **Backend** | <img alt="Python" title="Python" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg"> <img alt="FastAPI" title="FastAPI" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg"> <img alt="SQLAlchemy" title="SQLAlchemy" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlalchemy/sqlalchemy-original.svg"> <img alt="Pydantic" align="middle" height="26" src="https://img.shields.io/badge/Pydantic-24292f?style=flat-square&amp;logo=pydantic&amp;logoColor=E92063"> <img alt="Node.js" title="Node.js" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg"> <img alt="TypeScript" title="TypeScript" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg"> <img alt="NestJS" title="NestJS" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nestjs/nestjs-original.svg"> | Python, FastAPI, SQLAlchemy, Pydantic, Alembic; Node.js, TypeScript, NestJS |
| **Bancos de dados** | <img alt="PostgreSQL" title="PostgreSQL" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg"> <img alt="MySQL" title="MySQL" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg"> <img alt="MongoDB" title="MongoDB" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mongodb/mongodb-original.svg"> <img alt="Redis" title="Redis" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg"> | PostgreSQL, MySQL, MongoDB, Firebird, Redis |
| **Mensageria** | <img alt="RabbitMQ" title="RabbitMQ" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rabbitmq/rabbitmq-original.svg"> <img alt="Amazon SQS" title="Amazon SQS" width="26" height="26" align="middle" src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v23.1/dist/ApplicationIntegration/SimpleQueueService.png"> <img alt="Amazon SNS" title="Amazon SNS" width="26" height="26" align="middle" src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v23.1/dist/ApplicationIntegration/SimpleNotificationService.png"> | RabbitMQ, Amazon SQS, Amazon SNS |
| **Cloud** | <img alt="AWS" title="AWS" width="26" height="26" align="middle" src="https://skillicons.dev/icons?i=aws"> <img alt="Terraform" title="Terraform" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/terraform/terraform-original.svg"> <img alt="Linux" title="Linux" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"> | AWS, Terraform, Linux, infraestrutura como código |
| **DevOps** | <img alt="Docker" title="Docker" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg"> <img alt="GitHub Actions" title="GitHub Actions" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg"> <img alt="Nginx" title="Nginx" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nginx/nginx-original.svg"> <img alt="Traefik" title="Traefik" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/traefikproxy/traefikproxy-original.svg"> | Docker, Docker Compose, Nginx, Traefik, GitHub Actions, CI/CD, GHCR |
| **Observabilidade** | <img alt="Prometheus" title="Prometheus" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/prometheus/prometheus-original.svg"> <img alt="Grafana" title="Grafana" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/grafana/grafana-original.svg"> <img alt="OpenTelemetry" title="OpenTelemetry" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/opentelemetry/opentelemetry-original.svg"> <img alt="Amazon CloudWatch" title="Amazon CloudWatch" width="26" height="26" align="middle" src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v23.1/dist/ManagementGovernance/CloudWatch.png"> <img alt="AWS CloudTrail" title="AWS CloudTrail" width="26" height="26" align="middle" src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v23.1/dist/ManagementGovernance/CloudTrail.png"> | CloudWatch e CloudTrail para operação e auditoria na AWS; Prometheus, Grafana, OpenTelemetry, Loki e Tempo nos projetos do portfólio |
| **Segurança** | <img alt="JWT" height="26" align="middle" src="https://img.shields.io/badge/JWT-24292f?style=flat-square&amp;logo=jsonwebtokens&amp;logoColor=white"> <img alt="AWS IAM" title="AWS IAM" width="26" height="26" align="middle" src="https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v23.1/dist/SecurityIdentityCompliance/IdentityandAccessManagement.png"> | JWT, RBAC, mTLS, papéis do IAM e privilégio mínimo |

**Práticas de engenharia:** migrações de banco versionadas, testes automatizados, processamento em segundo plano com recuperação de falhas, builds reproduzíveis, infraestrutura como código e validação antes do rollout.

**Foco de estudo:** projeto de sistemas distribuídos e testes de confiabilidade sob falhas.

## GitHub em números

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Matheus-TecDev&amp;locale=pt-br&amp;show_icons=true&amp;hide_rank=true&amp;theme=github_dark">
  <img alt="Estatísticas de Matheus Freire no GitHub" width="410" align="top" src="https://github-readme-stats.vercel.app/api?username=Matheus-TecDev&amp;locale=pt-br&amp;show_icons=true&amp;hide_rank=true">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs?username=Matheus-TecDev&amp;locale=pt-br&amp;layout=compact&amp;langs_count=6&amp;theme=github_dark">
  <img alt="Linguagens mais usadas nos repositórios públicos" width="335" align="top" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Matheus-TecDev&amp;locale=pt-br&amp;layout=compact&amp;langs_count=6">
</picture>
</p>

<sub>Os percentuais refletem o código dos repositórios públicos, não o nível de domínio nem o tempo de uso. Consulte a <a href="https://github.com/Matheus-TecDev#js-contribution-activity-description">atividade de contribuições do GitHub</a> para ver a linha do tempo.</sub>
