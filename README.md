# Matheus Freire

**Backend Software Engineer** focused on Python, FastAPI, and relational databases. I build APIs and integrations for business-critical workflows and work on the AWS infrastructure that runs them.

<a href="https://www.credly.com/badges/19345c68-45b8-4f0f-ac74-972872d1b79d/public_url"><img src="https://images.credly.com/size/340x340/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" width="96" height="96" align="left" alt="Official AWS Certified Cloud Practitioner badge"></a>

**AWS Certified Cloud Practitioner**  
[Verify credential on Credly](https://www.credly.com/badges/19345c68-45b8-4f0f-ac74-972872d1b79d/public_url)

[LinkedIn](https://www.linkedin.com/in/matheusfreiredev/) · [Portfolio](https://portfolio-matheus-freire.vercel.app/) · [Email](mailto:matheus.tecnodev@gmail.com)

<br clear="left">

## Selected work

### [Relay](https://github.com/Matheus-TecDev/Relay) · Asynchronous event processing

- **Reliable delivery:** a transactional outbox records events and their publication intent together. Idempotent consumers, retries, and dead-letter reprocessing handle failures without assuming exactly-once delivery.
- **Visibility:** metrics, logs, and traces help operators diagnose failed jobs.

**Stack:** FastAPI, PostgreSQL, RabbitMQ, Redis, Docker Compose, OpenTelemetry, Prometheus, Grafana, Loki, Tempo. [CI runs](https://github.com/Matheus-TecDev/Relay/actions)

### [Sentinel](https://github.com/Matheus-TecDev/Sentinel) · Service monitoring and incident management

- **Monitoring:** scheduled HTTP checks automatically open and resolve incidents.
- **Consistency:** check results and incident transitions share one transaction. A PostgreSQL constraint prevents duplicate open incidents, and notifications go out after commit.

**Stack:** FastAPI, PostgreSQL, React, Docker Compose, Prometheus, Grafana, Loki. [CI runs](https://github.com/Matheus-TecDev/Sentinel/actions)

### [Platform Workflows](https://github.com/Matheus-TecDev/platform-workflows) · Reusable CI/CD

- **Delivery:** versioned GitHub Actions workflows give Python and React projects shared tests, security checks, and Docker publishing to GHCR with immutable image references.
- **Scope:** Sentinel uses the workflows. Deployment is outside the current scope.

**Stack:** GitHub Actions, Docker, GHCR, Trivy, Gitleaks.

### [TicketOps](https://github.com/Matheus-TecDev/TicketOps) · Service desk and audit trail

- **Workflow:** support requests become tickets with clear ownership and status.
- **Access and accountability:** role-based access, attachment permissions, and an audit trail track who can see a ticket and what changed.

**Stack:** FastAPI, SQLAlchemy, Alembic, PostgreSQL, React, Docker Compose, Pytest. [CI runs](https://github.com/Matheus-TecDev/TicketOps/actions)

### [Professional portfolio](https://github.com/Matheus-TecDev/portfolio-matheus-freire) · Engineering project walkthroughs

Project architecture, screenshots, and implementation evidence in English and Portuguese, with light and dark themes.

**Stack:** React, TypeScript, Vite. [Live site](https://portfolio-matheus-freire.vercel.app/)

### [AWS Hybrid Architecture in Practice](https://github.com/Matheus-TecDev/aws-hybrid-architecture-in-practice) · Architecture case study

A sanitized, documentation-only study of network boundaries, reverse proxying, private workloads, and legacy integration. It explains design trade-offs without publishing a deployable environment.

**Topics:** AWS VPC, EC2, Route 53, Nginx, Linux, Docker.

> Relay, Sentinel, and TicketOps are personal projects with local or CI validation. They do not claim customer adoption or production scale.

## Technical toolkit

| Area | Technologies | Tools used in professional or portfolio work |
| --- | --- | --- |
| **Backend** | <img alt="Python" title="Python" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg"> <img alt="FastAPI" title="FastAPI" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg"> <img alt="SQLAlchemy" title="SQLAlchemy" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlalchemy/sqlalchemy-original.svg"> <img alt="Pydantic" align="middle" height="22" src="https://img.shields.io/badge/Pydantic-24292f?style=flat-square&amp;logo=pydantic&amp;logoColor=E92063"> <img alt="Node.js" title="Node.js" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg"> <img alt="TypeScript" title="TypeScript" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg"> <img alt="NestJS" title="NestJS" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nestjs/nestjs-original.svg"> | Python, FastAPI, SQLAlchemy, Pydantic, Alembic; Node.js, TypeScript, NestJS |
| **Databases** | <img alt="PostgreSQL" title="PostgreSQL" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg"> <img alt="MySQL" title="MySQL" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg"> <img alt="MongoDB" title="MongoDB" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mongodb/mongodb-original.svg"> <img alt="Redis" title="Redis" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg"> | PostgreSQL, MySQL, MongoDB, Firebird, Redis |
| **Messaging** | <img alt="RabbitMQ" title="RabbitMQ" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rabbitmq/rabbitmq-original.svg"> | RabbitMQ, Amazon SQS, Amazon SNS |
| **Cloud** | <img alt="AWS" title="AWS" width="26" height="26" align="middle" src="https://skillicons.dev/icons?i=aws"> <img alt="Terraform" title="Terraform" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/terraform/terraform-original.svg"> <img alt="Linux" title="Linux" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"> | AWS, Terraform, Linux, infrastructure as code |
| **DevOps** | <img alt="Docker" title="Docker" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg"> <img alt="GitHub Actions" title="GitHub Actions" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg"> <img alt="Nginx" title="Nginx" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nginx/nginx-original.svg"> <img alt="Traefik" title="Traefik" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/traefikproxy/traefikproxy-original.svg"> | Docker, Docker Compose, Nginx, Traefik, GitHub Actions, CI/CD, GHCR |
| **Observability** | <img alt="Prometheus" title="Prometheus" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/prometheus/prometheus-original.svg"> <img alt="Grafana" title="Grafana" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/grafana/grafana-original.svg"> <img alt="OpenTelemetry" title="OpenTelemetry" width="26" height="26" align="middle" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/opentelemetry/opentelemetry-original.svg"> | CloudWatch and CloudTrail for AWS operations and auditing; Prometheus, Grafana, OpenTelemetry, Loki, and Tempo in portfolio projects |
| **Security** | <img alt="JWT" height="22" align="middle" src="https://img.shields.io/badge/JWT-24292f?style=flat-square&amp;logo=jsonwebtokens&amp;logoColor=white"> | JWT, RBAC, mTLS, IAM roles, and least privilege |

**Engineering practices:** versioned database migrations, automated tests, recoverable background processing, reproducible builds, infrastructure as code, and validation before rollout.

**Learning focus:** distributed-systems design and reliability testing under failure.

## GitHub at a glance

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Matheus-TecDev&amp;show_icons=true&amp;hide_rank=true&amp;theme=github_dark">
  <img alt="GitHub statistics for Matheus Freire" width="410" align="top" src="https://github-readme-stats.vercel.app/api?username=Matheus-TecDev&amp;show_icons=true&amp;hide_rank=true">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs?username=Matheus-TecDev&amp;layout=compact&amp;langs_count=6&amp;theme=github_dark">
  <img alt="Most-used languages across public repositories" width="335" align="top" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Matheus-TecDev&amp;layout=compact&amp;langs_count=6">
</picture>
</p>

<sub>Language shares reflect code in public repositories, not proficiency or time spent. See the native <a href="https://github.com/Matheus-TecDev#js-contribution-activity-description">GitHub contribution activity</a> for the timeline.</sub>
