# Matheus Freire

**Backend Software Engineer** focused on Python, FastAPI, and relational databases. I build APIs and integrations for business-critical workflows and work on the AWS infrastructure that runs them.

**AWS Certified Cloud Practitioner** · [Verify credential on Credly](https://www.credly.com/badges/19345c68-45b8-4f0f-ac74-972872d1b79d/public_url)

[LinkedIn](https://www.linkedin.com/in/matheusfreiredev/) · [Portfolio](https://portfolio-matheus-freire.vercel.app/) · [Email](mailto:matheus.tecnodev@gmail.com)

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

![Python](https://img.shields.io/badge/Python-374151?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-374151?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-374151?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-374151?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-374151?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-374151?style=flat-square)

| Area | Tools used in professional or portfolio work |
| --- | --- |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic, Alembic; Node.js, TypeScript, NestJS |
| Data | PostgreSQL, MySQL, MongoDB, Firebird, Redis |
| Messaging | RabbitMQ, Amazon SQS, Amazon SNS |
| Cloud and delivery | AWS, Terraform, Linux, Docker, Docker Compose, Nginx, Traefik, GitHub Actions, CI/CD, GHCR |
| Observability | CloudWatch and CloudTrail for AWS operations and auditing; Prometheus, Grafana, OpenTelemetry, Loki, and Tempo in portfolio projects |
| Security | JWT, RBAC, mTLS, IAM roles, and least privilege |

**Engineering practices:** versioned database migrations, automated tests, recoverable background processing, reproducible builds, infrastructure as code, and validation before rollout.

**Learning focus:** distributed-systems design and reliability testing under failure.
