# NanoClaw Project Plan

Author: Panida RUMRIANKIT

Revised: 11-03-2026

## Statement of Work

The project will produce a production-quality enhancement of **NanoClaw** — a lightweight, containerized personal AI assistant that connects to WhatsApp and routes user messages to Claude Code agents running inside isolated Linux containers. NanoClaw is designed as a minimalist alternative to larger frameworks, prioritizing code clarity over configuration complexity.

The application is containerized and deployable on any host running Docker on Windows, Linux, or macOS.

## Main Work and Features

### 1. Trivy Integration in CI/CD Pipeline

NanoClaw currently uses container isolation for security but lacks automated vulnerability scanning. The work involves:

- Integrating **Aqua Security Trivy** into the GitHub Actions CI/CD pipeline to scan container images on every push and pull request.
- Configuring fail-on-critical thresholds to block unsafe builds from being merged.
- Adding Trivy scanning for Node.js dependency vulnerabilities alongside `npm audit`.
- Generating and publishing a **Software Bill of Materials (SBOM)** as a CI artifact for supply chain transparency.

### 2. Centralized Monitoring and Anomaly Detection

NanoClaw currently relies on structured JSON logging in its Node.js orchestrator (for example, via loggers like Pino), but it does not yet expose a full observability pipeline with metrics aggregation, dashboards, or automated anomaly detection. The work involves deploying a full observability stack:

- **Prometheus** for metrics collection and alerting rules.
- **Grafana** for dashboard visualization.
- **Loki** for structured log aggregation (shipped from Pino).

Two dashboards will be built:

**Dashboard 1 — Operational Overview**
- Live message throughput graph
- Active containers gauge
- Queue depth by group
- Error rate trend (last 1h vs 24h)

**Dashboard 2 — Security Monitoring**
- Failed IPC auth attempts
- Container escape attempt timeline
- Unusual mount request patterns

### 3. Service Decomposition

NanoClaw currently runs as a single monolithic Node.js process with all components tightly coupled. The work involves decomposing the monolith into four independently deployable services:

- **API Gateway** — entry point for all external requests
- **WhatsApp Gateway** — handles WhatsApp channel communication
- **Orchestrator Service** — routes messages to Claude Code agents and manages container lifecycles
- **Scheduler Service** — handles scheduled/queued task execution

## Deployment Platform

### Platform: DigitalOcean

DigitalOcean provides a Linux VPS (Droplet) with full root access, satisfying all
deployment requirements:

- **Log and Metrics Collection**: Prometheus scrapes the `/metrics` endpoint exposed
  by NanoClaw services. Pino ships structured logs to Loki. Grafana is deployed as a
  sidecar container in the same Docker Compose stack, with data persisted on the
  Droplet volume.

- **Docker Compose Deployment**: All four decomposed services (API Gateway, WhatsApp
  Gateway, Orchestrator, Scheduler) and the full observability stack (Prometheus,
  Grafana, Loki) are deployed and managed via a single `docker-compose.yml` on
  the Droplet.

- **Gateway**: **Traefik** is used as the ingress gateway, deployed as a container
  within the Docker Compose stack and configured via Docker labels. Traefik handles:
  - TLS termination via Let's Encrypt
  - Routing external HTTPS traffic to the correct internal service
  - Exposing its own Prometheus metrics endpoint for gateway-level observability

## Timeline

|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | Set up CI pipeline with Trivy container image scanning. |
|           | Configure fail-on-critical policy and scan thresholds. |
|           | Add Trivy Node.js dependency scanning. |
|     2     | Generate and publish SBOM artifact in CI. |
|           | Document vulnerability scanning workflow. |
|           | Begin Prometheus instrumentation on the core process. |
|     3     | Deploy Prometheus + Grafana + Loki stack via Docker Compose. |
|           | Build Dashboard 1: Operational Overview. |
|     4     | Build Dashboard 2: Security Monitoring. |
|           | Integrate Loki log shipping from Pino. |
|           | Configure Grafana alerting rules for anomaly detection. |
|     5     | Decompose API Gateway and WhatsApp Gateway into separate services. |
|           | Define inter-service communication contracts. |
|     6     | Decompose Orchestrator Service and Scheduler Service. |
|           | Deploy all four services to the Droplet and verify end-to-end routing via Traefik. |
|           | Bug hunt, document revisions, and final demo preparation. |

## Iteration Plan

### Iteration 1 — 9–15 Mar

| | |
|---|---|
| **Goal** | Integrate Trivy into the CI/CD pipeline to establish automated vulnerability scanning for container images and Node.js dependencies on every code change. |
| **Major Work** | - Add Trivy scanning step to GitHub Actions workflow for container images. <br> - Configure fail-on-critical and fail-on-high severity thresholds to block unsafe merges. <br> - Add Trivy filesystem scan targeting `package.json` / `package-lock.json` for dependency CVEs. <br> - Test the pipeline end-to-end with a sample vulnerability to verify blocking behavior. |
| **Milestone** | A pull request is automatically blocked from merging when Trivy detects a critical vulnerability in the container image or Node.js dependencies. |

---

### Iteration 2 — 16–22 Mar

| | |
|---|---|
| **Goal** | Complete Trivy supply chain coverage by generating a Software Bill of Materials (SBOM) and begin laying the foundation for the observability stack. |
| **Major Work** | - Configure Trivy to generate an SBOM and upload it as a GitHub Actions artifact. <br> - Write documentation for the vulnerability scanning workflow in the wiki. <br> - Add Prometheus client library to the NanoClaw core process. <br> - Expose a `/metrics` HTTP endpoint with initial counters (message count, active containers). |
| **Milestone** | Every CI run produces a downloadable SBOM artifact, and the running NanoClaw process exposes a `/metrics` endpoint that Prometheus can scrape. |

---

### Iteration 3 — 23–29 Mar

| | |
|---|---|
| **Goal** | Deploy the full observability stack and deliver a working Operational Overview dashboard. |
| **Major Work** | - Add Prometheus, Grafana, and Loki services to `docker-compose.yml`. <br> - Configure Prometheus scrape targets for the NanoClaw metrics endpoint. <br> - Configure Loki as a Grafana data source and set up Pino log shipping to Loki. <br> - Build Dashboard 1 (Operational Overview): message throughput, active containers gauge, queue depth by group, error rate trend. |
| **Milestone** | Dashboard 1 is live in Grafana and displays real-time operational metrics from a running NanoClaw instance. |

---

### Iteration 4 — 30 Mar–5 Apr

| | |
|---|---|
| **Goal** | Complete the observability stack with security monitoring dashboards and automated anomaly alerting. |
| **Major Work** | - Instrument the codebase to emit security-relevant metrics (failed IPC auth attempts, mount request events). <br> - Build Dashboard 2 (Security Monitoring): failed IPC auth attempts, container escape attempt timeline, unusual mount request patterns. <br> - Define and configure Grafana alerting rules for anomaly thresholds (e.g., spike in auth failures). |
| **Milestone** | Dashboard 2 is live and a Grafana alert fires automatically when a simulated spike in failed IPC auth attempts exceeds the defined threshold. |

---

### Iteration 5 — 6–12 Apr

| | |
|---|---|
| **Goal** | Begin service decomposition by extracting the API Gateway and WhatsApp Gateway from the monolith into independently runnable services. |
| **Major Work** | - Define inter-service communication contracts (REST or gRPC interfaces). <br> - Extract and containerize the **API Gateway** service with its own `Dockerfile` and configuration. <br> - Extract and containerize the **WhatsApp Gateway** service. <br> - Update `docker-compose.yml` to run both new services alongside the remaining monolith. <br> - Write integration tests to verify message flow through the two new services. |
| **Milestone** | The API Gateway and WhatsApp Gateway run as independent containers, and a WhatsApp message successfully routes through both services to the remaining monolith. |

---

### Iteration 6 — 13–19 Apr

| | |
|---|---|
| **Goal** | Complete service decomposition by extracting the Orchestrator and Scheduler services, verify the full system end-to-end, and finalize all project deliverables. |
| **Major Work** | - Extract and containerize the **Orchestrator Service** (agent routing, container lifecycle management). <br> - Extract and containerize the **Scheduler Service** (queued and scheduled task execution). <br> - Update `docker-compose.yml` to orchestrate all four services together on the Droplet. <br> - Verify end-to-end message routing through Traefik across all four decomposed services. <br> - Bug hunt and fix critical issues found during testing. <br> - Revise all project documents and wiki. <br> - Prepare final demo. |
| **Milestone** | All four services run independently in Docker, a WhatsApp message is routed end-to-end through the fully decomposed architecture, and the final demo is ready. |
