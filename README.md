# Matheus Freire

**Backend Software Engineer** focused on Python, FastAPI, and relational databases. I build APIs and integrations for business-critical workflows, and I work on the infrastructure that runs them: AWS, Terraform, Docker, and Linux.

[LinkedIn](https://www.linkedin.com/in/matheusfreiredev/) · [Portfolio](https://portfolio-matheus-freire.vercel.app/) · [Email](mailto:matheus.tecnodev@gmail.com)

## Selected work

### [Relay](https://github.com/Matheus-TecDev/Relay) · Asynchronous event processing

Processes events that need reliable delivery and a recovery path when workers fail. A transactional outbox keeps event creation and publication intent together; idempotent consumers, retries, and dead-letter reprocessing handle failures without assuming exactly-once delivery. Metrics, logs, and traces make failures visible.

**Stack:** FastAPI, PostgreSQL, RabbitMQ, Redis, Docker Compose, OpenTelemetry, Prometheus, Grafana, Loki, Tempo. [CI runs](https://github.com/Matheus-TecDev/Relay/actions)

### [Sentinel](https://github.com/Matheus-TecDev/Sentinel) · Service monitoring and incident management

Runs scheduled HTTP checks and opens or resolves incidents automatically. Check results and incident transitions are saved in one transaction, a PostgreSQL constraint prevents duplicate open incidents, and notifications are sent after commit.

**Stack:** FastAPI, PostgreSQL, React, Docker Compose, Prometheus, Grafana, Loki. [CI runs](https://github.com/Matheus-TecDev/Sentinel/actions)

### [Platform Workflows](https://github.com/Matheus-TecDev/platform-workflows) · Reusable CI/CD

Reduces duplicated pipeline configuration across Python APIs and React apps. Versioned GitHub Actions workflows provide tests, security checks, and Docker image publishing to GHCR with immutable references. Sentinel is a public consumer; deployment itself is outside the current scope.

**Stack:** GitHub Actions, Docker, GHCR, Trivy, Gitleaks.

### [TicketOps](https://github.com/Matheus-TecDev/TicketOps) · Service desk and audit trail

Turns scattered support requests into tickets with clear ownership and status. Role-based access controls, attachment permissions, and an audit trail preserve who can see a ticket and what changed.

**Stack:** FastAPI, SQLAlchemy, Alembic, PostgreSQL, React, Docker Compose, Pytest. [CI runs](https://github.com/Matheus-TecDev/TicketOps/actions)

### [Professional portfolio](https://github.com/Matheus-TecDev/portfolio-matheus-freire) · Engineering project walkthroughs

Brings project architecture, screenshots, and implementation evidence into one place. The site supports English and Portuguese, with light and dark themes. **Stack:** React, TypeScript, Vite. [Live site](https://portfolio-matheus-freire.vercel.app/)

### [AWS Hybrid Architecture in Practice](https://github.com/Matheus-TecDev/aws-hybrid-architecture-in-practice) · Architecture case study

A sanitized, documentation-only case study on network boundaries, reverse proxying, private workloads, and legacy integration. It describes architecture and trade-offs, not a deployable environment. **Topics:** AWS VPC, EC2, Route 53, Nginx, Linux, Docker.

Relay, Sentinel, and TicketOps are personal projects. The repositories document local or CI validation, not customer adoption or production scale.

## Technical toolkit

| Area | Tools used in professional or portfolio work |
| --- | --- |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic, Alembic; Node.js, TypeScript, NestJS |
| Data | PostgreSQL, MySQL, MongoDB, Firebird, Redis |
| Messaging | RabbitMQ, Amazon SQS, Amazon SNS |
| Cloud and delivery | AWS, Terraform, Linux, Docker, Docker Compose, Nginx, Traefik, GitHub Actions, CI/CD, GHCR |
| Observability | CloudWatch and CloudTrail for AWS operations and auditing; Prometheus, Grafana, OpenTelemetry, Loki, and Tempo in portfolio projects |
| Security | JWT, RBAC, mTLS, IAM roles, and least privilege |

**Engineering practices:** versioned database migrations, automated tests, recoverable background processing, reproducible builds, infrastructure as code, and validation before rollout.

**Learning focus:** deeper distributed-systems design and reliability testing under failure.

## Certification

[![AWS Certified Cloud Practitioner](https://img.shields.io/badge/AWS_Cloud_Practitioner-Certified-374151?style=flat-square)](https://www.credly.com/badges/19345c68-45b8-4f0f-ac74-972872d1b79d/public_url)

[Verify AWS Certified Cloud Practitioner on Credly](https://www.credly.com/badges/19345c68-45b8-4f0f-ac74-972872d1b79d/public_url)
