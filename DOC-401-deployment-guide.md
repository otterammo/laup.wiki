# DOC-401: Deployment and Infrastructure Guide

# LAUP — LLM Agent Unification Provider

| Field          | Value                                           |
|----------------|-------------------------------------------------|
| Document ID    | DOC-401                                         |
| Version        | 1.0.0                                           |
| Status         | Draft                                           |
| Date           | 2026-02-25                                      |
| Authors        | Platform Operations Team                        |
| Audience       | Infrastructure Engineers, DevOps, Enterprise IT |
| Classification | Internal — Phase 4 Operations                   |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Deployment Topology Reference](#2-deployment-topology-reference)
3. [Cloud-Managed Setup](#3-cloud-managed-setup)
4. [Self-Hosted Kubernetes Deployment](#4-self-hosted-kubernetes-deployment)
5. [Hybrid Deployment](#5-hybrid-deployment)
6. [Configuration Reference](#6-configuration-reference)
7. [Upgrade Procedures](#7-upgrade-procedures)
8. [Backup and Restore](#8-backup-and-restore)
9. [Scaling Guide](#9-scaling-guide)
10. [Health Checks and Readiness](#10-health-checks-and-readiness)

---

## 1. Overview

This document is the primary operational reference for deploying and managing the LLM Agent Unification Provider (LAUP). It covers all three supported deployment topologies — cloud-managed SaaS, self-hosted Kubernetes, and hybrid — with complete configuration examples, operational procedures, and guidance for infrastructure teams responsible for running LAUP in production.

LAUP is a platform that unifies configuration synchronization, skill portability, permission enforcement, and agent handoff across a fleet of registered AI developer tools. The platform is architected in eight core services: the Config Sync Engine, Skill Registry Service, Memory/Context Store, Policy Evaluation Engine, Orchestration Bus, MCP Registry, Cost Aggregator, and Identity and Auth Service. Each service is stateless at the application tier and relies on shared backing stores — PostgreSQL with the pgvector extension, Redis Cluster, and a secrets management system — for persistent state. This separation of application logic from state enables horizontal scaling, rolling deployments, and zero-downtime upgrades.

All three deployment topologies share the same application code and behavior. They differ in which party operates which components and which network boundaries sensitive data crosses. The architecture principles documented in DOC-201 apply uniformly across all topologies: secrets never transit the platform in plaintext, policy evaluation fails closed under uncertainty, and all tool adapters maintain a local graceful degradation cache to ensure tool continuity when the platform is temporarily unreachable.

### 1.1 Intended Audience

This guide is written for three overlapping audiences:

**Infrastructure engineers** who are installing, configuring, or upgrading a self-hosted or hybrid LAUP deployment. These readers need the full self-hosted installation procedure, the complete `values.yaml` reference, the upgrade procedures, and the scaling guide.

**DevOps engineers and site reliability engineers** who are responsible for day-to-day operation of a running LAUP deployment. These readers need the health check and readiness section, the backup and restore procedures, and the scaling guide.

**Enterprise IT teams** evaluating or onboarding LAUP for the first time. These readers should start with the cloud-managed setup section and the deployment topology reference, then refer to deeper sections as their requirements grow.

Familiarity with Kubernetes, Helm, and PostgreSQL administration is assumed throughout the self-hosted and hybrid sections. The cloud-managed section assumes only familiarity with CLI tooling.

### 1.2 Prerequisites by Topology

The prerequisites for each topology are summarized here and expanded in their respective sections.

For the **cloud-managed topology**, you need an internet-connected developer machine, the ability to install npm packages globally, and an organizational account created through the LAUP sign-up portal.

For the **self-hosted topology**, you need a Kubernetes cluster at version 1.28 or later, Helm 3.12 or later on your workstation, a PostgreSQL 15 or later instance with the pgvector extension installed, a Redis 7 or later cluster, a TLS certificate for your platform ingress, an ingress controller (NGINX or Envoy), and a secrets management backend — either HashiCorp Vault 1.14 or later, or a cloud KMS service (AWS Secrets Manager, GCP Secret Manager, or Azure Key Vault).

For the **hybrid topology**, you need the same data-plane infrastructure as the self-hosted topology (PostgreSQL, Redis, secrets backend), plus a network path from your data-plane to LAUP's managed control plane over HTTPS and the ability to provision mTLS certificates for control-plane communication.

---

## 2. Deployment Topology Reference

LAUP supports three deployment topologies. The right choice depends on your organization's data residency requirements, operational capabilities, and time-to-value priorities. All three topologies deliver the same feature set; they differ in where data is stored, which party operates which infrastructure, and how much Kubernetes expertise is required.

### 2.1 Cloud-Managed (SaaS)

In the cloud-managed topology, LAUP hosts and operates everything: the API gateway, all application services, the PostgreSQL database, Redis, the secrets management cluster, and the observability stack. The only software installed by the customer is the tool adapter agents on each developer's machine and the `laup` CLI on operator workstations.

This topology is the fastest to reach a working state — a team can be fully onboarded within thirty minutes of signing up. It is best suited for commercial organizations that do not have strict requirements for data to remain on their own infrastructure and that prefer to avoid Kubernetes operational overhead.

The trade-off is reduced control over data residency and the shared-responsibility model for security. Canonical instruction files, memory entries, skill definitions, and audit logs are stored in LAUP's managed infrastructure. LAUP commits to regional data plane isolation (separate EU and US data planes), encryption at rest using AES-256, and strict per-tenant secret namespace isolation in Vault, but the customer cannot independently audit the physical location or access controls of the underlying storage.

For organizations with compliance requirements that mandate on-premises data storage or air-gapped network environments, the cloud-managed topology is not appropriate; they should use the self-hosted or hybrid topology instead.

### 2.2 Self-Hosted (Kubernetes)

In the self-hosted topology, the enterprise operates the complete LAUP platform on its own infrastructure using a LAUP-provided Helm chart. Both the control plane (API gateway, policy engine, identity service, skill registry, MCP registry) and the data plane (memory store, config sync engine, orchestration bus, cost aggregator) run within the enterprise's own Kubernetes cluster and network.

This topology provides full data sovereignty. No traffic from LAUP services crosses the enterprise's network boundary during normal operation; the only outbound connections are to tool vendor APIs (for MCP server health checks and IDE extension integrations) and to identity providers for OIDC/SAML federation. It is the appropriate choice for organizations with air-gapped environments (NFR-COMP-006), strict data residency regulations, or requirements to operate entirely on private infrastructure.

The trade-off is operational responsibility. The enterprise is responsible for provisioning and operating the Kubernetes cluster, the PostgreSQL database, Redis, Vault, the ingress controller, and TLS certificate management. Platform version upgrades are initiated and managed by the enterprise. LAUP provides the Helm chart, upgrade documentation, and a support channel, but does not access the customer's cluster directly.

### 2.3 Hybrid

In the hybrid topology, LAUP operates the control plane and the enterprise operates the data plane. Concretely: LAUP hosts the API gateway, Identity and Auth Service, Policy Evaluation Engine, Skill Registry, and MCP Registry. The enterprise hosts the Memory/Context Store, Config Sync Engine, Cost Aggregator, and the backing infrastructure those services depend on (PostgreSQL, Redis, Vault).

This topology achieves a balance between data sovereignty and managed-service convenience. Sensitive data — developer instruction files, memory entries, usage metrics — never leaves the customer's infrastructure. Policy enforcement, identity management, and skill distribution benefit from LAUP's managed service, eliminating the need to operate those control-plane components on-premises.

The hybrid topology requires a stable HTTPS connection from the customer's data plane to LAUP's control plane, and the customer must manage mTLS certificates for the data-plane-to-control-plane communication channel. It is appropriate for customers with strict data residency requirements for content data who do not need to operate fully in an air-gapped network.

### 2.4 Topology Comparison

| Criterion                     | Cloud-Managed          | Self-Hosted            | Hybrid                          |
|-------------------------------|------------------------|------------------------|---------------------------------|
| Time to first deployment      | Under 30 minutes       | 2–4 hours              | 3–5 hours                       |
| Data residency control        | Regional choice only   | Full                   | Full for data plane             |
| Air-gapped network support    | No                     | Yes                    | No (control plane HTTPS required)|
| Kubernetes required           | No                     | Yes                    | Yes (data plane only)           |
| Operational responsibility    | LAUP                   | Customer               | Shared                          |
| Platform upgrade management   | Automatic (LAUP)       | Customer-initiated     | Mixed                           |
| Secrets management            | LAUP-managed Vault     | Customer-operated      | Customer-operated (data plane)  |
| Best for                      | Commercial enterprise  | Air-gapped / sovereign | Data-sensitive, ops-capable     |

---

## 3. Cloud-Managed Setup

This section describes how to start using LAUP in the cloud-managed topology. The steps below take a new organization from sign-up to a fully connected tool fleet in approximately thirty minutes.

### 3.1 Create an Organization

Navigate to `https://app.laup.dev/signup` and create an account using your corporate email address. LAUP supports Google Workspace, Microsoft Entra ID, and email/password for initial account creation. After sign-up, you will be prompted to create an organization. The organization is the top-level tenant boundary in LAUP: all configuration, policies, skills, users, and billing are scoped to an organization.

During organization creation you will select a data plane region (US or EU) and a plan tier. Organization names are globally unique within a region. Once created, the organization cannot be moved to a different region, so choose carefully.

After your organization is created, you will land on the organization dashboard. Take note of your organization slug — it appears in the URL and is used by the `laup` CLI to address your organization.

### 3.2 Install the LAUP CLI

The `laup` CLI is the primary operator tool for managing a LAUP deployment from the command line. Install it globally using npm:

```bash
npm install -g @laup/cli
```

Verify the installation completed successfully:

```bash
laup --version
# Expected output:
# laup/2.1.0 darwin-arm64 node/v22.11.0
```

The CLI requires Node.js 20 or later. If your Node.js version is older, update it before proceeding. The CLI binary is also available as a standalone download from `https://releases.laup.dev/cli/latest` for environments where npm is not available.

### 3.3 Authenticate

Authenticate the CLI against your organization:

```bash
laup login
```

This opens a browser window to complete the OAuth 2.0 PKCE flow. After authentication, the CLI stores a short-lived access token and a refresh token in `~/.laup/credentials.json`. The access token has a one-hour TTL; the CLI automatically refreshes it using the refresh token, so interactive re-authentication is not required during normal use.

For non-interactive environments (CI/CD pipelines, automation scripts), use a service account token instead:

```bash
laup login --token $LAUP_SERVICE_ACCOUNT_TOKEN
```

Service account tokens are created in the Admin Web UI under Settings > Service Accounts. They do not expire automatically but should be rotated periodically.

After login, set your active organization context if your account belongs to multiple organizations:

```bash
laup org use my-org-slug
```

### 3.4 Install Tool Adapters

Tool adapters are installed on developer machines to connect AI tools to the LAUP platform. In the cloud-managed topology, adapter packages are distributed through the LAUP CLI. Install adapters for the tools your organization uses:

```bash
laup adapter install claude-code cursor windsurf
```

You can install adapters for all supported tools at once, or list only the tools your organization has licensed:

```bash
laup adapter install --all
```

The adapter installer downloads the adapter package for your operating system and places the adapter binary in the LAUP local agent directory (`~/.laup/adapters/`). It then starts the adapter background process and registers it with the platform using the developer's authenticated session.

Each adapter runs as a lightweight background process. On macOS it is registered as a launchd service; on Linux it is registered as a systemd user service; on Windows it is registered as a Windows Service. The adapter starts automatically when the developer logs in and runs silently in the background during normal operation.

### 3.5 Verify the Deployment

After installing adapters, verify that all components are reachable and all adapters are connected:

```bash
laup status
```

Expected output for a healthy cloud-managed deployment:

```text
LAUP Status — Organization: my-org-slug
Region: us-east-1
Platform version: 2.1.0

Control Plane
  API Gateway         ✓ healthy (p95: 18ms)
  Identity & Auth     ✓ healthy
  Policy Engine       ✓ healthy (cache age: 2s)
  Skill Registry      ✓ healthy (10,243 skills indexed)
  MCP Registry        ✓ healthy (7 servers registered)

Adapters (this machine)
  claude-code         ✓ connected (last sync: 3s ago)
  cursor              ✓ connected (last sync: 4s ago)
  windsurf            ✓ connected (last sync: 4s ago)

Memory / Context Store
  Backend             ✓ healthy
  Session memories    12
  Project memories    847

No issues detected. All systems operational.
```

If any component shows as degraded or unreachable, run `laup status --verbose` for detailed diagnostics including TLS handshake status and authentication token validity.

---

## 4. Self-Hosted Kubernetes Deployment

This section covers the complete installation of LAUP on a Kubernetes cluster managed by your organization. Follow these steps in order; the installation is not idempotent across partial runs.

### 4.1 Prerequisites

Before beginning the Helm installation, verify that the following infrastructure is available and correctly configured.

**Kubernetes cluster.** LAUP requires Kubernetes 1.28 or later. LAUP is tested and supported on Amazon EKS, Google GKE, Azure AKS, and upstream Kubernetes distributions (k3s, RKE2). The cluster must have at least three nodes available for LAUP workloads; for a production installation, six nodes (three for the application tier, three for the stateful tier) are recommended. Node sizes and resource requirements are documented in Section 4.7.

**Helm.** Helm 3.12 or later must be installed on the workstation you will use to run the installation. Verify with `helm version`.

**PostgreSQL 15 or later with pgvector.** LAUP requires a PostgreSQL database with the `pgvector` extension installed (version 0.7.0 or later). The `pgvector` extension provides the vector similarity search capability used by the Memory/Context Store. Install and enable the extension on your database before running the Helm installation:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

LAUP requires a dedicated database (not a shared database with other applications) and a dedicated PostgreSQL user with `CREATEDB` and full privileges on the LAUP database. LAUP runs schema migrations automatically on startup; the database user must have DDL privileges during the initial installation and each upgrade.

The database must be reachable from the Kubernetes cluster, either within the same cluster (as a StatefulSet) or as an external managed service. For production deployments, a managed PostgreSQL service (Amazon RDS, Google Cloud SQL, Azure Database for PostgreSQL) with point-in-time recovery enabled is strongly recommended.

**Redis 7 or later.** LAUP uses Redis for the session state store, the policy evaluation cache, and the work queue for the Config Sync Engine's propagation dispatch. Redis Cluster mode is required for production deployments with more than one Config Sync Engine replica.

**Secrets backend.** One of the following must be available: HashiCorp Vault 1.14 or later (recommended), AWS Secrets Manager, GCP Secret Manager, or Azure Key Vault. The secrets backend is used to store all credential values (MCP server credentials, tool API keys) as opaque references. LAUP will not start without a configured and reachable secrets backend.

**TLS certificates.** LAUP's ingress must be served over TLS 1.3. Obtain a TLS certificate for your platform FQDN (e.g., `laup.internal.example.com`) from your organization's CA or a public CA (Let's Encrypt). LAUP does not manage certificate issuance; use cert-manager or your existing certificate management workflow.

**Ingress controller.** LAUP requires an ingress controller that supports WebSocket traffic (for tool adapter persistent connections). NGINX Ingress Controller and Envoy Gateway are both supported. The ingress controller must be installed and operational before LAUP is installed.

### 4.2 Adding the Helm Repository

Add the LAUP Helm chart repository to your local Helm configuration:

```bash
helm repo add laup https://charts.laup.dev
helm repo update
```

Verify that the repository was added and the chart is available:

```bash
helm search repo laup
# Expected output:
# NAME            CHART VERSION   APP VERSION   DESCRIPTION
# laup/laup       2.1.0           2.1.0         LLM Agent Unification Provider
```

### 4.3 Preparing the values.yaml

All installation parameters are supplied through a `values.yaml` file passed to Helm. The file below is a complete, minimal production-ready configuration. Replace all placeholder values (shown in angle brackets) with values appropriate to your environment before running the install.

```yaml
# values.yaml — LAUP Self-Hosted Deployment
# Replace all <placeholder> values before installing.

global:
  # The fully qualified domain name at which the LAUP API gateway will be reachable.
  # This must match the CN or a SAN on your TLS certificate.
  hostname: laup.internal.example.com

  # Organization slug — must match the organization created in the LAUP portal.
  # For fully air-gapped installations, this is an arbitrary identifier.
  orgSlug: my-org-slug

  # Deployment environment label. Included in all telemetry labels.
  # Accepted values: production, staging, development
  environment: production

  # Docker image pull secret name. Create this secret before installing:
  # kubectl create secret docker-registry laup-registry \
  #   --docker-server=registry.laup.dev \
  #   --docker-username=<your-registry-user> \
  #   --docker-password=<your-registry-token> \
  #   -n laup
  imagePullSecrets:
    - name: laup-registry

  # Platform version. Pin this to a specific release for reproducible deployments.
  imageTag: "2.1.0"

# ─── Database Configuration ───────────────────────────────────────────────────
database:
  # Connection string for the LAUP primary PostgreSQL database.
  # The laup user must have full DDL and DML privileges on this database.
  # Format: postgresql://<user>:<password>@<host>:<port>/<dbname>?sslmode=require
  # Use a Kubernetes secret reference rather than embedding credentials here.
  # See the secretsRef section below for how to provide this securely.
  connectionStringSecretRef:
    secretName: laup-db-credentials
    key: connection-string

  # Maximum number of connections each LAUP service pod will hold in its pool.
  # Total connections consumed = poolSize × (replicas for each service).
  # Ensure your PostgreSQL max_connections setting accommodates this.
  poolSize: 10

  # Whether LAUP should run schema migrations automatically on startup.
  # Set to false only if you are managing migrations manually using the
  # laup db migrate CLI command.
  autoMigrate: true

  # Maximum time (in seconds) LAUP will wait for a database connection
  # before failing startup with a connectivity error.
  connectionTimeoutSeconds: 30

# ─── Redis Configuration ───────────────────────────────────────────────────────
redis:
  # Connection string for Redis. For Redis Cluster, provide the cluster
  # discovery endpoint. For Redis Sentinel, use the sentinel URL format.
  # Format (standalone): redis://<host>:<port>/0
  # Format (cluster):    redis+cluster://<host1>:<port>,<host2>:<port>/0
  connectionStringSecretRef:
    secretName: laup-redis-credentials
    key: connection-string

  # Maximum number of idle connections per pod in the Redis connection pool.
  maxIdleConnections: 20

  # TTL for cached policy rule sets in Redis. The Policy Evaluation Engine
  # reloads the policy cache from PostgreSQL if the cached value is older than
  # this TTL or if a cache invalidation signal is received.
  policyCacheTTLSeconds: 5

  # TTL for session-scope memory entries. Session memories are evicted from
  # Redis automatically after this period.
  sessionMemoryTTLSeconds: 86400  # 24 hours

# ─── Secrets Backend ──────────────────────────────────────────────────────────
secrets:
  # Backend to use for credential storage.
  # Accepted values: vault, aws, gcp, azure
  backend: vault

  vault:
    # Address of the Vault server reachable from the Kubernetes cluster.
    address: https://vault.internal.example.com:8200

    # Vault authentication method used by LAUP services.
    # "kubernetes" is recommended for Kubernetes deployments — LAUP service
    # accounts are bound to Vault roles via the Kubernetes auth method.
    # Accepted values: kubernetes, token, approle
    authMethod: kubernetes

    # Vault Kubernetes auth mount path.
    kubernetesAuthPath: auth/kubernetes

    # Vault role name bound to the LAUP Kubernetes service account.
    kubernetesRole: laup-platform

    # Vault KV secrets engine mount path used for LAUP secret storage.
    secretsMount: secret/laup

    # Vault namespace (Vault Enterprise only). Leave empty for open source Vault.
    namespace: ""

  # Uncomment this block and comment out the vault block to use AWS Secrets Manager.
  # aws:
  #   region: us-east-1
  #   # LAUP will use the pod's IAM role (IRSA) for authentication.
  #   # Ensure the pod's service account is annotated with the IAM role ARN.
  #   iamRoleArn: arn:aws:iam::123456789012:role/laup-secrets-role
  #   # Prefix for all secrets created by LAUP in Secrets Manager.
  #   secretPrefix: laup/production/

  # Uncomment this block to use GCP Secret Manager.
  # gcp:
  #   projectId: my-gcp-project
  #   # LAUP will use Workload Identity for authentication.
  #   # Ensure the pod's KSA is bound to the GCP service account via Workload Identity.
  #   serviceAccountEmail: laup-platform@my-gcp-project.iam.gserviceaccount.com

  # Uncomment this block to use Azure Key Vault.
  # azure:
  #   vaultUrl: https://my-laup-vault.vault.azure.net/
  #   # LAUP will use Managed Identity for authentication.
  #   # Assign the Key Vault Secrets Officer role to the pod's managed identity.
  #   clientId: <managed-identity-client-id>

# ─── TLS Configuration ────────────────────────────────────────────────────────
tls:
  # Name of the Kubernetes TLS secret containing the certificate and private key.
  # Create this secret before installing:
  # kubectl create secret tls laup-tls \
  #   --cert=path/to/tls.crt --key=path/to/tls.key \
  #   -n laup
  secretName: laup-tls

  # Minimum TLS version. LAUP requires TLS 1.2 at minimum; 1.3 is recommended.
  minVersion: "1.3"

# ─── Ingress ──────────────────────────────────────────────────────────────────
ingress:
  enabled: true

  # Ingress class name. Match your installed ingress controller.
  # Common values: nginx, envoy, traefik
  className: nginx

  annotations:
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
    # These annotations are required to support WebSocket connections from
    # tool adapter local agents. Without them, persistent adapter connections
    # will be terminated by the ingress after the default timeout.
    nginx.ingress.kubernetes.io/proxy-http-version: "1.1"
    nginx.ingress.kubernetes.io/configuration-snippet: |
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";

# ─── Identity Provider ────────────────────────────────────────────────────────
identity:
  # OIDC configuration for integrating with your enterprise identity provider.
  # LAUP's Identity and Auth Service federates with external IdPs using OIDC.
  oidc:
    enabled: true
    # OIDC issuer URL of your identity provider.
    issuerUrl: https://idp.example.com/oidc
    # Client ID registered with your identity provider for LAUP.
    clientId: laup-platform
    # Client secret reference. Store the client secret in a Kubernetes secret.
    clientSecretRef:
      secretName: laup-idp-credentials
      key: client-secret
    # Scopes to request from the identity provider.
    scopes:
      - openid
      - profile
      - email
      - groups

  # SAML configuration (use instead of or in addition to OIDC for legacy IdPs).
  saml:
    enabled: false
    # metadataUrl: https://idp.example.com/saml/metadata
    # entityId: https://laup.internal.example.com/saml/metadata

  # SCIM 2.0 provisioning (automated user lifecycle management via your IdP).
  scim:
    enabled: true
    # A Kubernetes secret containing the SCIM bearer token.
    # Your IdP will use this token to authenticate SCIM provisioning requests.
    tokenSecretRef:
      secretName: laup-scim-credentials
      key: bearer-token

# ─── Orchestration Bus ────────────────────────────────────────────────────────
orchestrationBus:
  # Message broker backend for the Orchestration Bus.
  # Accepted values: kafka, nats
  backend: kafka

  kafka:
    # Bootstrap server addresses for the Kafka cluster.
    bootstrapServers:
      - kafka-broker-1.internal.example.com:9092
      - kafka-broker-2.internal.example.com:9092
      - kafka-broker-3.internal.example.com:9092

    # Topic prefix for all LAUP topics. Useful when sharing a Kafka cluster.
    topicPrefix: laup.production.

    # Number of partitions for high-throughput topics.
    # Increase this value if you need to scale the Config Sync Engine beyond
    # the recommended replica count.
    partitionsPerTopic: 12

    # TLS configuration for Kafka connections.
    tls:
      enabled: true
      secretName: laup-kafka-tls

  # Uncomment to use NATS JetStream instead of Kafka.
  # nats:
  #   servers:
  #     - nats://nats-1.internal.example.com:4222
  #     - nats://nats-2.internal.example.com:4222
  #   streamName: LAUP_PRODUCTION
  #   credentialsSecretRef:
  #     secretName: laup-nats-credentials
  #     key: nats-credentials

# ─── Observability ────────────────────────────────────────────────────────────
observability:
  # OpenTelemetry collector endpoint for trace and metric export.
  # LAUP exports OTLP over gRPC to this endpoint.
  otlpEndpoint: http://otel-collector.observability.svc.cluster.local:4317

  # Trace sampling rate for success paths (0.0 to 1.0).
  # Error paths are always sampled at 100%.
  successSamplingRate: 0.01

  # Log level for all LAUP services.
  # Accepted values: debug, info, warn, error
  logLevel: info

# ─── Feature Flags ────────────────────────────────────────────────────────────
features:
  # Enable the skill marketplace (public skill discovery and installation).
  # Disable in air-gapped environments where the marketplace cannot reach the internet.
  skillMarketplace: true

  # Enable automatic memory extraction at session end.
  automaticMemoryExtraction: true

  # Enable the agent handoff (AHP) feature.
  agentHandoff: true

  # Enable cost aggregation and budget enforcement.
  costAggregation: true

  # Enable the emergency kill-switch capability.
  emergencyKillSwitch: true

# ─── Service Resource Limits ─────────────────────────────────────────────────
# Resource requests and limits for each LAUP service.
# These are the recommended values for a production deployment handling
# up to 500 concurrent developer sessions. Scale up for larger deployments;
# refer to Section 9 (Scaling Guide) for thresholds.

services:
  apiGateway:
    replicas: 3
    resources:
      requests:
        cpu: "500m"
        memory: "512Mi"
      limits:
        cpu: "2"
        memory: "1Gi"

  configSyncEngine:
    replicas: 3
    resources:
      requests:
        cpu: "500m"
        memory: "512Mi"
      limits:
        cpu: "2"
        memory: "1Gi"

  skillRegistry:
    replicas: 2
    resources:
      requests:
        cpu: "250m"
        memory: "512Mi"
      limits:
        cpu: "1"
        memory: "1Gi"

  memoryStore:
    replicas: 2
    resources:
      requests:
        cpu: "500m"
        memory: "1Gi"
      limits:
        cpu: "2"
        memory: "2Gi"

  policyEngine:
    replicas: 3
    resources:
      requests:
        cpu: "250m"
        memory: "256Mi"
      limits:
        cpu: "1"
        memory: "512Mi"

  mcpRegistry:
    replicas: 2
    resources:
      requests:
        cpu: "250m"
        memory: "256Mi"
      limits:
        cpu: "1"
        memory: "512Mi"

  costAggregator:
    replicas: 2
    resources:
      requests:
        cpu: "250m"
        memory: "256Mi"
      limits:
        cpu: "1"
        memory: "512Mi"

  identityAuth:
    replicas: 3
    resources:
      requests:
        cpu: "500m"
        memory: "512Mi"
      limits:
        cpu: "2"
        memory: "1Gi"

  orchestrationBus:
    # The Orchestration Bus adapter (not Kafka itself) runs as a LAUP service.
    replicas: 2
    resources:
      requests:
        cpu: "250m"
        memory: "256Mi"
      limits:
        cpu: "1"
        memory: "512Mi"
```

### 4.4 Creating Required Kubernetes Secrets

Before running the Helm installation, create the Kubernetes secrets referenced in `values.yaml`. These secrets must exist in the `laup` namespace before the pods start.

Create the namespace first:

```bash
kubectl create namespace laup
```

Create the database credentials secret. The connection string should include the password; it will be injected as an environment variable into each LAUP service pod:

```bash
kubectl create secret generic laup-db-credentials \
  --from-literal=connection-string="postgresql://laup:YOUR_DB_PASSWORD@postgres.internal.example.com:5432/laup?sslmode=require" \
  -n laup
```

Create the Redis credentials secret:

```bash
kubectl create secret generic laup-redis-credentials \
  --from-literal=connection-string="redis://:YOUR_REDIS_PASSWORD@redis.internal.example.com:6379/0" \
  -n laup
```

Create the identity provider client secret:

```bash
kubectl create secret generic laup-idp-credentials \
  --from-literal=client-secret="YOUR_IDP_CLIENT_SECRET" \
  -n laup
```

Create the SCIM bearer token:

```bash
kubectl create secret generic laup-scim-credentials \
  --from-literal=bearer-token="$(openssl rand -base64 32)" \
  -n laup
```

Create the TLS secret for the ingress:

```bash
kubectl create secret tls laup-tls \
  --cert=tls.crt \
  --key=tls.key \
  -n laup
```

Create the Docker registry pull secret (obtain your registry credentials from the LAUP portal under Settings > Registry Access):

```bash
kubectl create secret docker-registry laup-registry \
  --docker-server=registry.laup.dev \
  --docker-username=YOUR_REGISTRY_USER \
  --docker-password=YOUR_REGISTRY_TOKEN \
  -n laup
```

### 4.5 Installing LAUP

With the namespace, secrets, and `values.yaml` prepared, run the Helm installation:

```bash
helm install laup laup/laup \
  --namespace laup \
  --create-namespace \
  -f values.yaml \
  --timeout 10m \
  --wait
```

The `--wait` flag causes Helm to poll until all pods reach the Running state or the timeout expires. The initial installation takes approximately three to five minutes, primarily due to schema migration time on the first startup of the Config Sync Engine.

If the installation fails, inspect the failing pod logs before attempting a retry:

```bash
kubectl get pods -n laup
kubectl logs -n laup deployment/laup-config-sync-engine --previous
```

### 4.6 Verifying the Installation

After the Helm install completes, verify that all pods are running and all readiness probes are passing:

```bash
kubectl get pods -n laup
```

Expected output for a healthy installation:

```text
NAME                                          READY   STATUS    RESTARTS   AGE
laup-api-gateway-6d8f9c7b4-jxk2p             1/1     Running   0          4m
laup-api-gateway-6d8f9c7b4-n9vqr             1/1     Running   0          4m
laup-api-gateway-6d8f9c7b4-wt8ms             1/1     Running   0          4m
laup-config-sync-engine-5c7b8d9f4-kqp7r      1/1     Running   0          4m
laup-config-sync-engine-5c7b8d9f4-m2xvn      1/1     Running   0          4m
laup-config-sync-engine-5c7b8d9f4-t6hw9      1/1     Running   0          4m
laup-skill-registry-7f4d5c6b8-8nzpj          1/1     Running   0          4m
laup-skill-registry-7f4d5c6b8-vk3qw          1/1     Running   0          4m
laup-memory-store-8b9c4d5f6-2mxhk            1/1     Running   0          4m
laup-memory-store-8b9c4d5f6-r7qzp            1/1     Running   0          4m
laup-policy-engine-9d4e5f6c7-4pxmn           1/1     Running   0          4m
laup-policy-engine-9d4e5f6c7-8kvzj           1/1     Running   0          4m
laup-policy-engine-9d4e5f6c7-q2wth           1/1     Running   0          4m
laup-mcp-registry-4f5c6d7b9-6nqkr            1/1     Running   0          4m
laup-mcp-registry-4f5c6d7b9-p9xzm            1/1     Running   0          4m
laup-cost-aggregator-3c4d5e6f8-7mkpq         1/1     Running   0          4m
laup-cost-aggregator-3c4d5e6f8-b5nvw         1/1     Running   0          4m
laup-identity-auth-2b3c4d5e7-9qxmk           1/1     Running   0          4m
laup-identity-auth-2b3c4d5e7-n4pvj           1/1     Running   0          4m
laup-identity-auth-2b3c4d5e7-w7tzr           1/1     Running   0          4m
laup-orchestration-bus-1a2b3c4d6-5rkpn       1/1     Running   0          4m
laup-orchestration-bus-1a2b3c4d6-j8mqz       1/1     Running   0          4m
```

All pods should show `1/1` in the READY column and `Running` in the STATUS column. Any pod in a `CrashLoopBackOff` or `Error` state requires investigation; examine its logs with `kubectl logs -n laup <pod-name>`.

After confirming pod health, run the platform health check using the CLI:

```bash
laup health --url https://laup.internal.example.com
```

Expected output:

```text
LAUP Health Check — https://laup.internal.example.com
Platform version: 2.1.0

Services
  API Gateway              ✓ healthy
  Config Sync Engine       ✓ healthy (schema version: 47)
  Skill Registry           ✓ healthy
  Memory Store             ✓ healthy (pgvector extension: 0.7.2)
  Policy Engine            ✓ healthy (rules loaded: 12, cache age: 1s)
  MCP Registry             ✓ healthy
  Cost Aggregator          ✓ healthy
  Identity & Auth          ✓ healthy (OIDC federation: active)
  Orchestration Bus        ✓ healthy (broker: kafka, lag: 0)

Backing Store
  PostgreSQL               ✓ connected (pool: 8/10 connections in use)
  Redis                    ✓ connected (cluster nodes: 3)
  Secrets Backend (vault)  ✓ connected (seal status: unsealed)

All health checks passed.
```

### 4.7 Resource Requirements

The table below specifies the CPU and memory resource requests and limits for each LAUP service. These values correspond to the defaults in `values.yaml` and are sized for a production deployment with up to 500 concurrent developer sessions. The Policy Evaluation Engine is CPU-intensive during cache reload events; the Memory Store service is memory-intensive due to vector embedding operations.

| Service                | CPU Request | CPU Limit | Memory Request | Memory Limit | Typical Replica Count |
|------------------------|-------------|-----------|----------------|--------------|-----------------------|
| API Gateway            | 500m        | 2         | 512Mi          | 1Gi          | 3                     |
| Config Sync Engine     | 500m        | 2         | 512Mi          | 1Gi          | 3                     |
| Skill Registry         | 250m        | 1         | 512Mi          | 1Gi          | 2                     |
| Memory Store           | 500m        | 2         | 1Gi            | 2Gi          | 2                     |
| Policy Engine          | 250m        | 1         | 256Mi          | 512Mi        | 3                     |
| MCP Registry           | 250m        | 1         | 256Mi          | 512Mi        | 2                     |
| Cost Aggregator        | 250m        | 1         | 256Mi          | 512Mi        | 2                     |
| Identity & Auth        | 500m        | 2         | 512Mi          | 1Gi          | 3                     |
| Orchestration Bus      | 250m        | 1         | 256Mi          | 512Mi        | 2                     |

Total resource envelope for the defaults above: approximately 22 CPU cores and 28 GiB of memory across all pods at the requested (reserved) level. Plan your cluster node sizing accordingly, leaving headroom for burst above the limits.

### 4.8 Persistent Volume Claims

LAUP services that require persistent storage beyond the backing PostgreSQL and Redis instances use Kubernetes PersistentVolumeClaims. The following PVCs are created by the Helm chart:

| PVC Name                           | Mount Path                    | Capacity | Access Mode     | Purpose                                  |
|------------------------------------|-------------------------------|----------|-----------------|------------------------------------------|
| laup-adapter-cache-{pod}           | /var/laup/adapter-cache       | 5Gi      | ReadWriteOnce   | Local graceful degradation cache per adapter host |
| laup-audit-buffer-{pod}            | /var/laup/audit-buffer        | 10Gi     | ReadWriteOnce   | Write-ahead audit log buffer before Kafka delivery |
| laup-skill-assets-{pod}            | /var/laup/skill-assets        | 20Gi     | ReadWriteMany   | Shared skill binary assets (ReadWriteMany requires NFS or cloud file storage) |

The `laup-skill-assets` PVC requires a storage class that supports `ReadWriteMany` (RWX) access mode, such as NFS, AWS EFS, GCP Filestore, or Azure Files. If your cluster does not have an RWX-capable storage class, configure skill asset storage to use cloud object storage instead:

```yaml
# In values.yaml:
skillRegistry:
  assetStorage:
    backend: s3
    bucket: my-laup-skill-assets
    region: us-east-1
```

### 4.9 Network Requirements

LAUP requires the following network connectivity:

**Ingress (inbound to the Kubernetes cluster):**

| Port | Protocol | Purpose |
|------|----------|---------|
| 443  | HTTPS/TLS 1.3 | API gateway, tool adapter WebSocket connections, Admin Web UI |
| 80   | HTTP     | Redirect to HTTPS (optional; recommended for developer convenience) |

**Egress (outbound from the Kubernetes cluster):**

| Destination | Port | Protocol | Purpose |
|-------------|------|----------|---------|
| Your identity provider | 443 | HTTPS | OIDC/SAML federation, token introspection |
| Your Vault instance | 8200 | HTTPS | Secrets management (if using Vault) |
| Kafka or NATS brokers | 9092/4222 | TCP | Orchestration Bus (if using external brokers) |
| Tool vendor APIs (Anthropic, etc.) | 443 | HTTPS | MCP server health checks, IDE extension communications |
| LAUP registry (for upgrades) | 443 | HTTPS | Image pulls, Helm chart updates |
| OTEL collector | 4317 | gRPC | Telemetry export |

**Developer machine to cluster (tool adapter connections):**

Each developer machine running tool adapter agents must be able to reach the LAUP API gateway on port 443 over HTTPS and maintain a persistent WebSocket connection. Ensure that your network perimeter does not terminate WebSocket connections after a short idle timeout. The adapters send a keep-alive ping every 30 seconds to maintain the connection.

---

## 5. Hybrid Deployment

The hybrid topology splits the LAUP platform into a LAUP-managed control plane and a customer-operated data plane. This section describes how to deploy and configure the customer-operated data-plane components and register them with LAUP's managed control plane.

### 5.1 What LAUP Hosts

In the hybrid topology, LAUP operates and is responsible for the following services in its managed cloud infrastructure:

- **API Gateway** — receives all developer CLI and Admin Web UI requests; routes them to the appropriate service in the control or data plane.
- **Identity and Auth Service** — handles OAuth 2.0 / OIDC / SAML authentication and SCIM provisioning. Developer authentication tokens are issued by LAUP's managed identity service.
- **Policy Evaluation Engine** — stores and evaluates Cedar policy rules. Policy decisions are returned to your data-plane components over an encrypted channel.
- **Skill Registry Service** — hosts the skill marketplace, manages skill publishing and versioning, and distributes skills to your tool adapters.
- **MCP Registry** — maintains the MCP server catalog and propagates registrations to your tool adapters.

None of the data managed by these control-plane services contains the content of your canonical instruction files, memory entries, or usage metrics. Policy rules contain action patterns and resource identifiers but not the content of the instructions themselves.

### 5.2 What You Host

Your data-plane deployment on your own infrastructure includes:

- **Memory/Context Store** — holds all memory entries written by your developers' agent sessions. Semantic search queries are processed locally by your pgvector instance.
- **Config Sync Engine** — manages canonical instruction documents and propagates them to your tool adapters. Instruction content never leaves your network.
- **Cost Aggregator** — collects and stores LLM usage events from your tool adapters and enforces budget limits.
- **Backing Infrastructure** — PostgreSQL with pgvector, Redis Cluster, your secrets backend (Vault or cloud KMS), and an ingress controller for the data-plane services.

### 5.3 Installing the Data-Plane Components

The LAUP Helm chart supports a hybrid mode that installs only the data-plane services:

```bash
helm install laup-data-plane laup/laup \
  --namespace laup \
  --create-namespace \
  -f values.yaml \
  --set topology=hybrid \
  --timeout 10m \
  --wait
```

Your `values.yaml` for the hybrid topology uses the same structure as the self-hosted values file, with the following additions:

```yaml
# values.yaml additions for hybrid topology
topology: hybrid

controlPlane:
  # The endpoint of LAUP's managed control plane for your region.
  # Obtain this from the LAUP Admin Web UI under Settings > Hybrid Deployment.
  endpoint: https://control.us.laup.dev

  # mTLS configuration for data-plane-to-control-plane communication.
  # Your data-plane services present this client certificate to authenticate
  # themselves with LAUP's control plane. Generate this certificate pair
  # from the LAUP portal under Settings > Hybrid Deployment > mTLS Certificates.
  mtls:
    clientCertSecretRef:
      secretName: laup-control-plane-mtls
      key: tls.crt
    clientKeySecretRef:
      secretName: laup-control-plane-mtls
      key: tls.key
    # The CA certificate used to verify LAUP's control-plane TLS certificate.
    caSecretRef:
      secretName: laup-control-plane-ca
      key: ca.crt

# Disable control-plane services in hybrid mode.
# These are operated by LAUP and must not be installed locally.
services:
  policyEngine:
    enabled: false
  skillRegistry:
    enabled: false
  mcpRegistry:
    enabled: false
  identityAuth:
    enabled: false
  apiGateway:
    # The API gateway runs in hybrid mode — it proxies control-plane requests
    # to LAUP's managed endpoint and routes data-plane requests locally.
    enabled: true
    hybridProxyEnabled: true
```

### 5.4 Registering the Data Plane with the Control Plane

After your data-plane services are running, register them with LAUP's managed control plane using the CLI. This tells the control plane where to send policy cache invalidation signals, skill distribution events, and agent handoff packets:

```bash
laup hybrid register \
  --config-sync-endpoint https://laup.internal.example.com/config-sync \
  --memory-store-endpoint https://laup.internal.example.com/memory \
  --cost-aggregator-endpoint https://laup.internal.example.com/cost
```

After registration, verify that the control plane can reach your data-plane endpoints:

```bash
laup hybrid status
```

Expected output:

```text
Hybrid Deployment Status
Control Plane (LAUP-managed): https://control.us.laup.dev
Data Plane (your infrastructure): https://laup.internal.example.com

Component Reachability
  Config Sync Engine    ✓ reachable (round-trip: 12ms)
  Memory Store          ✓ reachable (round-trip: 11ms)
  Cost Aggregator       ✓ reachable (round-trip: 13ms)

mTLS Verification
  Client certificate    ✓ valid (expires: 2027-02-25)
  Server certificate    ✓ valid

Data Plane Registration
  Organization          my-org-slug
  Registered at         2026-02-25T09:00:00Z
  Last heartbeat        2026-02-25T09:14:45Z (15s ago)

Hybrid deployment is healthy.
```

### 5.5 mTLS Certificate Management

The mTLS certificates that authenticate your data plane to LAUP's control plane are issued with a one-year validity period. LAUP sends a certificate expiry warning at 30 days and 7 days before expiration. To rotate certificates before they expire:

1. Generate a new certificate signing request from the LAUP portal under Settings > Hybrid Deployment > mTLS Certificates > Rotate.
2. Download the new certificate pair.
3. Update the Kubernetes secret: `kubectl create secret tls laup-control-plane-mtls --cert=new-tls.crt --key=new-tls.key -n laup --dry-run=client -o yaml | kubectl apply -f -`
4. The data-plane services reload the certificate automatically within 60 seconds without requiring a pod restart.

---

## 6. Configuration Reference

This section provides a comprehensive reference for all LAUP platform configuration options. For the self-hosted and hybrid topologies, all options are set in `values.yaml` and applied via `helm upgrade`. In the cloud-managed topology, most options are set through the Admin Web UI or the `laup config` CLI commands.

### 6.1 Database Configuration

```yaml
database:
  # Primary connection string (provided via secret reference in production).
  connectionStringSecretRef:
    secretName: laup-db-credentials
    key: connection-string

  # Read replica connection string for read-heavy operations (optional).
  # If specified, the Memory Store uses this endpoint for semantic search queries,
  # reducing load on the primary.
  readReplicaConnectionStringSecretRef:
    secretName: laup-db-read-credentials
    key: connection-string

  # Connection pool configuration.
  poolSize: 10                    # Max connections per pod
  minIdle: 2                      # Minimum idle connections kept warm
  connectionTimeoutSeconds: 30    # Fail startup if DB unreachable after this
  statementTimeoutSeconds: 60     # Abort queries that run longer than this
  idleTimeoutSeconds: 600         # Close idle connections after this duration

  # Schema migration settings.
  autoMigrate: true               # Run migrations on pod startup
  migrationTimeoutSeconds: 300    # Fail if migrations take longer than this

  # Whether to enable pgvector for the Memory Store.
  # Requires the vector extension to be installed in PostgreSQL.
  pgvectorEnabled: true

  # Embedding dimensions for the vector store.
  # Must match the dimensions output by your configured embedding model.
  # Common values: 1536 (OpenAI text-embedding-3-small), 3072 (text-embedding-3-large)
  vectorDimensions: 1536
```

### 6.2 Redis Configuration

```yaml
redis:
  connectionStringSecretRef:
    secretName: laup-redis-credentials
    key: connection-string

  maxIdleConnections: 20
  connectionTimeoutSeconds: 5
  readTimeoutSeconds: 3
  writeTimeoutSeconds: 3

  # Key prefix for all Redis keys written by LAUP.
  # Useful when sharing a Redis instance with other applications.
  keyPrefix: "laup:production:"

  # Policy cache TTL — how long the Policy Evaluation Engine holds a cached
  # policy rule set before considering it stale.
  policyCacheTTLSeconds: 5

  # Session memory TTL — session-scope memory entries expire after this duration.
  sessionMemoryTTLSeconds: 86400  # 24 hours

  # Config sync state TTL — how long adapter connection state is retained
  # in Redis for an adapter that has not reconnected after disconnection.
  adapterStateTTLSeconds: 604800  # 7 days
```

### 6.3 Secrets Backend

All four supported secrets backends share a common interface. Only one backend may be configured at a time.

```yaml
secrets:
  backend: vault   # vault | aws | gcp | azure

  vault:
    address: https://vault.internal.example.com:8200
    authMethod: kubernetes   # kubernetes | token | approle
    kubernetesAuthPath: auth/kubernetes
    kubernetesRole: laup-platform
    secretsMount: secret/laup
    namespace: ""            # Vault Enterprise only
    # Maximum time to wait for a Vault operation before failing.
    timeoutSeconds: 10
    # Whether to verify Vault's TLS certificate.
    # Set to false only in development environments.
    tlsVerify: true

  aws:
    region: us-east-1
    # IAM role ARN for IRSA (IAM Roles for Service Accounts).
    # If empty, the pod's instance profile is used.
    iamRoleArn: ""
    secretPrefix: "laup/production/"
    timeoutSeconds: 10

  gcp:
    projectId: my-gcp-project
    serviceAccountEmail: laup-platform@my-gcp-project.iam.gserviceaccount.com
    timeoutSeconds: 10

  azure:
    vaultUrl: https://my-laup-vault.vault.azure.net/
    clientId: <managed-identity-client-id>
    timeoutSeconds: 10
```

### 6.4 TLS Configuration

```yaml
tls:
  secretName: laup-tls
  minVersion: "1.3"        # 1.2 | 1.3

  # Cipher suites allowed for TLS 1.2 connections.
  # TLS 1.3 cipher suites are fixed by the protocol and cannot be configured.
  # Only relevant if minVersion is 1.2.
  cipherSuites:
    - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
    - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256

  # Whether to require client certificates for mTLS on the API gateway.
  # Set to true only for fully private deployments where all clients present certs.
  requireClientCert: false
```

### 6.5 Identity Provider

```yaml
identity:
  oidc:
    enabled: true
    issuerUrl: https://idp.example.com/oidc
    clientId: laup-platform
    clientSecretRef:
      secretName: laup-idp-credentials
      key: client-secret
    scopes:
      - openid
      - profile
      - email
      - groups

    # Claims mapping — tells LAUP which OIDC claim to use for each field.
    claimsMapping:
      userId: sub
      email: email
      groups: groups
      displayName: name

    # Session token configuration.
    sessionTokenTTLSeconds: 3600        # 1 hour access token lifetime
    refreshTokenTTLSeconds: 86400       # 24 hour refresh token lifetime
    maxSessionDurationSeconds: 86400    # Force re-authentication after 24 hours

  saml:
    enabled: false
    metadataUrl: https://idp.example.com/saml/metadata
    entityId: https://laup.internal.example.com/saml/metadata
    acsPath: /auth/saml/acs
    sloPath: /auth/saml/slo
    # Name ID format expected from the IdP.
    nameIdFormat: urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress
    # Attribute mapping for SAML assertions.
    attributeMapping:
      email: http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress
      groups: http://schemas.microsoft.com/ws/2008/06/identity/claims/groups

  scim:
    enabled: true
    tokenSecretRef:
      secretName: laup-scim-credentials
      key: bearer-token
    # Default role assigned to newly provisioned users.
    defaultRole: developer
    # Whether to automatically de-provision users when removed from the IdP.
    autoDeprovision: true
```

### 6.6 Feature Flags

```yaml
features:
  # Skill marketplace — public skill discovery. Disable in air-gapped environments.
  skillMarketplace: true

  # Automatic memory extraction at session end using the AI extraction pipeline.
  automaticMemoryExtraction: true

  # Minimum confidence threshold for automatic memory extraction.
  # Facts below this threshold are discarded or queued for human review.
  memoryExtractionConfidenceThreshold: 0.75

  # Whether extracted memories go into a human review queue before persistence.
  memoryExtractionReviewQueue: false

  # Agent handoff via Agent Handoff Packets (AHP).
  agentHandoff: true

  # AHP schema version negotiation at handoff time.
  ahpSchemaVersionNegotiation: true

  # Cost aggregation and budget enforcement.
  costAggregation: true

  # Emergency kill-switch accessible to security-admin role.
  emergencyKillSwitch: true

  # Whether to enable the git-backed instruction store (ADR AD-01).
  # Default is database-backed. Set to true only if you have configured
  # the gitBackedStore section below.
  gitBackedStore: false
```

### 6.7 Service Resource Limits

Resource limits are configured per service under the `services` key in `values.yaml`. Each service block accepts the following structure:

```yaml
services:
  <serviceName>:
    replicas: <int>              # Number of pod replicas
    resources:
      requests:
        cpu: "<milliCPU>m"       # CPU request (e.g., "500m" = 0.5 cores)
        memory: "<MiB>Mi"        # Memory request
      limits:
        cpu: "<cores>"           # CPU limit (e.g., "2" = 2 cores)
        memory: "<GiB>Gi"        # Memory limit

    # Horizontal Pod Autoscaler configuration (optional).
    hpa:
      enabled: true
      minReplicas: 2
      maxReplicas: 10
      targetCPUUtilizationPercentage: 70
      targetMemoryUtilizationPercentage: 80
```

All services support HPA. The recommended HPA target is 70% CPU utilization for stateless services. See Section 9 for per-service scaling guidance and thresholds.

---

## 7. Upgrade Procedures

LAUP uses semantic versioning. Minor version upgrades (e.g., 2.0 to 2.1) add features and may include non-breaking changes to the database schema. Patch version upgrades (e.g., 2.1.0 to 2.1.1) are bug fixes only and never include schema changes. Major version upgrades (e.g., 2.x to 3.0) may include breaking changes and require reviewing the migration guide in the release notes.

All upgrades follow the same procedure regardless of the version increment type. The procedure below applies to self-hosted and hybrid deployments. Cloud-managed customers receive upgrades automatically from LAUP during off-peak maintenance windows.

### 7.1 Pre-Upgrade Checklist

Before upgrading any production deployment, complete the following checks:

**Review the release notes.** Check the LAUP changelog at `https://docs.laup.dev/changelog` for breaking changes, deprecated configuration keys, and migration notes. For major version upgrades, read the dedicated migration guide carefully. Note any values.yaml configuration changes required by the new version.

**Verify the current deployment is healthy.** Run `laup health` and confirm all services report healthy. Do not upgrade a degraded deployment; resolve any existing issues first.

**Update the Helm repository.**

```bash
helm repo update
helm search repo laup --versions | head -10
```

**Verify the target version is available.**

```bash
helm show chart laup/laup --version 2.1.0
```

### 7.2 Taking a Database Backup

Always take a point-in-time database backup before upgrading. The LAUP backup command captures the current state of the PostgreSQL database and stores it to your configured backup destination:

```bash
laup backup create \
  --dest s3://your-bucket/laup-backups \
  --tag pre-upgrade-2.1.0
```

Wait for the backup to complete before proceeding:

```bash
laup backup status --latest
# Expected output:
# Backup ID: bkp_2026022509001234
# Status:    completed
# Size:      4.2 GB
# Duration:  47s
# Destination: s3://your-bucket/laup-backups/2026-02-25/bkp_2026022509001234
```

For PostgreSQL instances with point-in-time recovery enabled (recommended for production), also note the current LSN position for rollback reference:

```bash
psql -h your-postgres-host -U laup -d laup -c "SELECT pg_current_wal_lsn();"
```

### 7.3 Running the Upgrade

Update the `imageTag` field in your `values.yaml` to the target version:

```yaml
global:
  imageTag: "2.1.0"
```

Run the Helm upgrade:

```bash
helm upgrade laup laup/laup \
  --namespace laup \
  --version 2.1.0 \
  -f values.yaml \
  --timeout 15m \
  --wait
```

### 7.4 Rolling Deployment and Zero-Downtime Guarantee

LAUP uses Kubernetes rolling deployments for all services. Helm's upgrade will update each service's Deployment one pod at a time, waiting for the new pod to pass its readiness probe before terminating the old pod. Because all LAUP services are stateless at the application tier, this rolling strategy guarantees zero downtime from the perspective of API clients and tool adapters.

Tool adapters that hold persistent WebSocket connections will experience a brief reconnection during the upgrade of the API Gateway pods. The adapter's exponential backoff reconnection logic handles this transparently; adapters reconnect within five seconds and resume normal operation. The adapter's local graceful degradation cache ensures that tool operation continues without interruption during the reconnection window.

Monitor the rollout progress:

```bash
kubectl rollout status deployment/laup-api-gateway -n laup
kubectl rollout status deployment/laup-config-sync-engine -n laup
```

### 7.5 Database Schema Migrations

LAUP applies database schema migrations automatically as part of the upgrade. The first pod of each service that starts after an upgrade runs the migration job before signaling readiness. Because migrations run before the readiness probe passes, the old version of the service continues handling traffic until the migration completes and the new pod is ready.

Migrations are designed to be backward-compatible: new columns are always added as nullable, old columns are deprecated before removal, and data transformations are performed in background migration jobs rather than blocking DDL statements. This means the database schema after a migration is compatible with both the old and new version of the application simultaneously, enabling safe rollback if needed.

For large databases (> 100 GB), some migrations may take several minutes. Monitor migration progress:

```bash
kubectl logs -n laup deployment/laup-config-sync-engine -c migration --follow
```

### 7.6 Rollback Procedure

If issues are detected after an upgrade, roll back using Helm:

```bash
helm rollback laup -n laup
```

Helm rolls back to the previous release revision. The rollback applies the same rolling deployment strategy as the upgrade. If the database schema was changed during the upgrade, the schema changes remain in place after the rollback — the rolled-back application version is written to tolerate the new schema (because migrations are backward-compatible as described above).

If a rollback is insufficient and you need to restore the database to the pre-upgrade state, use the database restore procedure in Section 8.3.

After a rollback, file a support ticket with LAUP using `laup support ticket --collect-diagnostics`. Include the rollback reason, any error logs, and the output of `laup health --verbose`.

---

## 8. Backup and Restore

This section defines the backup and restore procedures for LAUP, the recovery objectives the platform targets, and the recommended schedule for backup testing.

### 8.1 What to Back Up

LAUP's persistent data lives in three systems. Each has different backup priorities and procedures:

**PostgreSQL — highest priority.** The PostgreSQL database is the canonical store for all LAUP state: canonical instruction documents (and their full version history), skill definitions, policy rules, MCP server registrations, audit logs, user accounts, role assignments, organization configuration, and cost aggregation summaries. Loss of this database without a recent backup would be catastrophic. This database must have point-in-time recovery (PITR) enabled, and automated daily snapshots must be retained for a minimum of 30 days.

**Redis — low priority, can be rebuilt.** Redis holds ephemeral session state: the policy evaluation cache, adapter connection state, and session-scope memory entries. All of this data can be rebuilt from PostgreSQL or from reconnecting adapters after a Redis failure. Redis data does not need to be backed up for disaster recovery purposes; however, for faster recovery from Redis failures, enabling Redis Cluster persistence (AOF or RDB) reduces the time to rebuild the cache from cold.

**Vault (or cloud KMS) — separate procedure.** The secrets management backend holds all credential values. These must be backed up using Vault's own backup mechanisms (Vault's raft snapshot for raft-backed Vault, or cloud KMS provider's built-in redundancy). LAUP's `laup backup create` command does not back up Vault; use Vault's native backup tooling. Losing Vault without a backup means losing all MCP server credentials and tool API keys registered with LAUP — they would need to be re-registered.

### 8.2 Backup Procedure

LAUP provides a built-in backup command that captures the PostgreSQL database and exports it to an S3-compatible destination:

```bash
laup backup create --dest s3://your-bucket/laup-backups
```

The backup command creates a compressed, encrypted PostgreSQL dump using `pg_dump` in the custom format. It uploads the result to the specified destination with a timestamped path:

```text
s3://your-bucket/laup-backups/
  2026-02-25/
    bkp_2026022500001234.pgdump.gz.enc
    bkp_2026022500001234.manifest.json
  2026-02-24/
    ...
```

The manifest file contains the backup timestamp, PostgreSQL version, LAUP version, database size, checksum, and the command needed to restore from this backup.

Automate daily backups by running this command on a schedule. In Kubernetes, use a CronJob:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: laup-backup
  namespace: laup
spec:
  schedule: "0 2 * * *"      # 02:00 UTC daily
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: laup-backup
          containers:
            - name: backup
              image: registry.laup.dev/laup/cli:2.1.0
              command:
                - laup
                - backup
                - create
                - --dest
                - s3://your-bucket/laup-backups
              env:
                - name: LAUP_SERVICE_ACCOUNT_TOKEN
                  valueFrom:
                    secretKeyRef:
                      name: laup-backup-credentials
                      key: token
          restartPolicy: OnFailure
```

### 8.3 Restore Procedure

To restore LAUP from a backup, follow these steps in order. This procedure assumes you have a replacement PostgreSQL instance (same version) available and that Vault has been restored separately.

Stop the LAUP services to prevent writes to the database during the restore:

```bash
kubectl scale deployment --all --replicas=0 -n laup
```

Run the restore command, specifying the backup timestamp or the specific backup path:

```bash
laup backup restore \
  --from s3://your-bucket/laup-backups/2026-02-25 \
  --db-connection-string "postgresql://laup:YOUR_PASSWORD@new-postgres:5432/laup?sslmode=require"
```

The restore command downloads the backup, decrypts it, and loads it into the target database using `pg_restore`. Monitor the output for errors:

```text
Restore in progress...
  Downloading: bkp_2026022500001234.pgdump.gz.enc (4.2 GB)
  Verifying checksum... ok
  Decrypting... ok
  Restoring to postgresql://laup@new-postgres:5432/laup
  Restoring schema... done
  Restoring data... done (142 tables, 8.7M rows)
  Restoring indexes... done
  Restore completed in 8m 42s.
```

Update the database connection string in your `values.yaml` if the database hostname changed, then restart the platform:

```bash
helm upgrade laup laup/laup --namespace laup -f values.yaml --wait
```

Verify the restored deployment is healthy:

```bash
laup health
```

### 8.4 Recovery Objectives

| Metric                            | Target | Method                                                           |
|-----------------------------------|--------|------------------------------------------------------------------|
| Recovery Point Objective (RPO)    | < 1 hour | PostgreSQL PITR with WAL archiving to S3; achieves near-continuous recovery point |
| Recovery Time Objective (RTO)     | < 4 hours | Full platform recovery from backup including database restore and service restart |
| Backup validation                 | Quarterly | Restore drill to a separate environment; verify data integrity and `laup health` passes |

Achieving the < 1 hour RPO requires PostgreSQL point-in-time recovery to be configured on your database instance. Managed PostgreSQL services (Amazon RDS, Google Cloud SQL, Azure Database for PostgreSQL) provide PITR with default retention periods of 7 to 35 days. For self-managed PostgreSQL, configure WAL archiving to an S3-compatible destination using `archive_command` in `postgresql.conf`.

A daily snapshot backup alone provides an RPO of up to 24 hours, which is insufficient for production deployments. PITR combined with daily snapshots is the minimum recommended configuration.

### 8.5 Backup Testing

A backup that has never been tested cannot be trusted. Schedule a quarterly restore drill:

1. Provision a separate, isolated database instance in a test environment.
2. Run `laup backup restore` against the most recent backup to the test instance.
3. Point a staging LAUP deployment at the test database.
4. Run `laup health` and verify all services pass their checks.
5. Spot-check key data: confirm at least one instruction document, one skill, and one policy rule from the production snapshot are present and correctly structured.
6. Record the total restore duration and compare against the RTO target.
7. Decommission the test environment.

Document the results of each drill and track the restore duration over time. If restore time approaches or exceeds the RTO target, investigate whether database size growth has outpaced the restore bandwidth and adjust the backup strategy accordingly.

---

## 9. Scaling Guide

LAUP's services are designed to scale horizontally at the application tier. This section describes how each component scales, the metrics that signal when scaling is needed, and the specific actions to take.

### 9.1 API Gateway

The API Gateway is fully stateless. Each pod handles incoming HTTP and WebSocket connections independently. The gateway scales horizontally by adding replicas; there is no inter-pod state to synchronize.

**When to scale.** Scale when CPU utilization across the API Gateway deployment exceeds 70% for more than five consecutive minutes, or when p95 response latency exceeds 150ms (the platform SLO is p95 < 200ms and you want headroom before the SLO is breached).

**How to scale.** Enable the HPA configuration in `values.yaml` and set appropriate min/max replica counts:

```yaml
services:
  apiGateway:
    hpa:
      enabled: true
      minReplicas: 3
      maxReplicas: 20
      targetCPUUtilizationPercentage: 70
```

For deployments expecting sustained traffic spikes (e.g., company-wide agent fleet rollouts), pre-scale by setting `minReplicas` higher rather than relying on HPA to react. HPA adds pods within two minutes, but the first wave of traffic may arrive before the new pods are ready.

### 9.2 Config Sync Engine

The Config Sync Engine maintains persistent WebSocket connections to all registered tool adapter local agents. Each pod manages a share of the total adapter connection pool; Redis Cluster stores the connection state so any pod can handle a reconnecting adapter.

The Config Sync Engine also processes instruction propagation jobs from the Orchestration Bus. Each pod maintains a pool of propagation workers. Scaling the Config Sync Engine adds both adapter connection capacity and propagation throughput.

**When to scale.** Scale when the propagation p95 latency for instruction updates exceeds 20 seconds (the SLO target is < 30 seconds), or when the adapter connection pool utilization across all pods exceeds 80%.

**How to scale.** Add replicas in `values.yaml` or via the HPA:

```yaml
services:
  configSyncEngine:
    hpa:
      enabled: true
      minReplicas: 3
      maxReplicas: 15
      targetCPUUtilizationPercentage: 70
```

Additionally, increase the number of Kafka (or NATS) partitions for the sync topics if the Orchestration Bus is the bottleneck. The partition count must be increased on the broker before scaling the consumer pods:

```bash
# For Kafka:
kafka-topics.sh --bootstrap-server kafka:9092 \
  --alter --topic laup.production.sync.instructions \
  --partitions 24
```

### 9.3 Memory Store

The Memory Store has two distinct scaling dimensions: write throughput (handled by the PostgreSQL primary) and read/search throughput (handled by the PostgreSQL primary or read replicas).

For most deployments, the Memory Store service pods are the first to saturate at high query rates due to the compute cost of vector similarity queries. Scale the service pods horizontally to add query parallelism. When the PostgreSQL primary CPU exceeds 70% on vector search queries, add read replicas and configure the Memory Store to route search queries to replicas.

**When to scale application pods.** Scale when Memory Store pod CPU exceeds 70%, or when p95 semantic search latency exceeds 200ms (the SLO target is p95 < 300ms).

**When to scale PostgreSQL.** Add read replicas when the PostgreSQL primary CPU averages above 60% over a one-hour period. Configure the Memory Store to distribute search load:

```yaml
database:
  readReplicaConnectionStringSecretRef:
    secretName: laup-db-read-credentials
    key: connection-string
```

For organizations with very large memory stores (> 10 million entries per organization), consider migrating to a dedicated vector database (Weaviate or Qdrant) rather than pgvector. This migration is performed by following the DOC-211 ADR migration procedure.

### 9.4 Policy Engine

The Policy Evaluation Engine is stateless and CPU-bound during Cedar policy evaluation. Each evaluation request is fast (p99 < 10ms) but the aggregate request rate can be very high — every agent tool action generates an evaluation request. The policy engine scales horizontally without coordination.

**When to scale.** Scale when Policy Engine pod CPU exceeds 70%, or when p99 policy evaluation latency exceeds 8ms (giving 2ms of headroom before the 10ms SLO).

```yaml
services:
  policyEngine:
    hpa:
      enabled: true
      minReplicas: 3
      maxReplicas: 20
      targetCPUUtilizationPercentage: 70
```

The Policy Engine maintains an in-memory Cedar policy rule cache with a 5-second TTL. Adding more replicas does not increase cache coordination overhead, as each pod maintains its own independent cache invalidated by signals from the Orchestration Bus.

### 9.5 Orchestration Bus

The Orchestration Bus throughput is primarily limited by the Kafka (or NATS) broker tier, not by the LAUP service pods. Scale in two stages: first, add Kafka broker capacity and increase topic partition counts; second, add Orchestration Bus service pods to match the consumer parallelism to the partition count.

**When to scale.** Scale when consumer group lag for any LAUP topic exceeds 1,000 messages, or when the Orchestration Bus pod CPU exceeds 70%.

Add Kafka broker nodes first, then increase partition counts:

```bash
# Check consumer group lag:
kafka-consumer-groups.sh --bootstrap-server kafka:9092 \
  --describe --group laup-policy-cache-invalidation

# Increase partitions on the lagging topic:
kafka-topics.sh --bootstrap-server kafka:9092 \
  --alter --topic laup.production.events \
  --partitions 24
```

After increasing partition counts, scale the Orchestration Bus pods to match:

```yaml
services:
  orchestrationBus:
    replicas: 6   # Match or exceed the partition count for the busiest topic
```

### 9.6 Scaling Summary

| Component             | Scale Unit    | Scaling Method              | Key Metric to Watch                   | Threshold to Act |
|-----------------------|---------------|-----------------------------|---------------------------------------|------------------|
| API Gateway           | Pod replicas  | HPA (CPU)                   | CPU utilization, p95 response latency | CPU > 70%, p95 > 150ms |
| Config Sync Engine    | Pod replicas  | HPA (CPU) + Kafka partitions| Propagation latency, adapter conn count | Prop p95 > 20s   |
| Memory Store          | Pod replicas + DB read replicas | HPA (CPU) + PostgreSQL scale-out | Search latency, DB CPU | Search p95 > 200ms, DB CPU > 60% |
| Policy Engine         | Pod replicas  | HPA (CPU)                   | Evaluation latency, CPU               | p99 > 8ms, CPU > 70% |
| Orchestration Bus     | Kafka partitions + pod replicas | Partition expansion + replica count | Consumer group lag | Lag > 1,000 msgs |
| Identity & Auth       | Pod replicas  | HPA (CPU)                   | Token validation latency, CPU         | p95 > 40ms, CPU > 70% |
| Skill Registry        | Pod replicas  | HPA (CPU)                   | Search latency, CPU                   | p95 > 400ms, CPU > 70% |

---

## 10. Health Checks and Readiness

### 10.1 Platform-Level Health Check

The `laup health` command performs a comprehensive health check across all LAUP services and their dependencies. It is the primary tool for assessing platform state after deployment, after upgrades, and during incident investigation.

```bash
laup health
```

Full output for a healthy self-hosted deployment:

```text
LAUP Health Check
Platform version: 2.1.0
Cluster:          production (self-hosted)
Checked at:       2026-02-25T09:00:00Z

Services
  API Gateway              ✓ healthy   (pods: 3/3 ready, p95: 18ms)
  Config Sync Engine       ✓ healthy   (pods: 3/3 ready, schema: v47, adapters: 142)
  Skill Registry           ✓ healthy   (pods: 2/2 ready, skills indexed: 10,243)
  Memory Store             ✓ healthy   (pods: 2/2 ready, pgvector: 0.7.2)
  Policy Engine            ✓ healthy   (pods: 3/3 ready, rules: 12, cache age: 2s)
  MCP Registry             ✓ healthy   (pods: 2/2 ready, servers: 7)
  Cost Aggregator          ✓ healthy   (pods: 2/2 ready)
  Identity & Auth          ✓ healthy   (pods: 3/3 ready, OIDC: active, SCIM: active)
  Orchestration Bus        ✓ healthy   (pods: 2/2 ready, broker: kafka, lag: 0)

Backing Stores
  PostgreSQL               ✓ healthy   (primary: connected, pool: 18/30)
  Redis                    ✓ healthy   (cluster nodes: 3, connected: yes)
  Secrets Backend (vault)  ✓ healthy   (seal: unsealed, auth: kubernetes)

Ingress
  TLS certificate          ✓ valid     (expires: 2027-01-15, 324 days)
  WebSocket connectivity   ✓ passing

Identity
  OIDC federation          ✓ active    (issuer: https://idp.example.com/oidc)
  SAML                     - disabled

Observability
  OTEL collector           ✓ reachable (endpoint: otel-collector:4317)

All health checks passed. Platform is fully operational.
```

For verbose output including per-endpoint latency breakdowns and full dependency status, use `laup health --verbose`. For machine-readable output suitable for monitoring integration, use `laup health --output json`.

### 10.2 Kubernetes Probe Endpoints

Each LAUP service exposes standardized probe endpoints. Configure these in your monitoring system and in the Helm chart (they are pre-configured by default).

| Service             | Liveness Probe               | Readiness Probe                          | Startup Probe                     |
|---------------------|------------------------------|------------------------------------------|-----------------------------------|
| API Gateway         | `GET /internal/live`         | `GET /internal/ready`                    | `GET /internal/startup`           |
| Config Sync Engine  | `GET /internal/live`         | `GET /internal/ready` (includes DB check)| `GET /internal/startup` (waits for migration) |
| Skill Registry      | `GET /internal/live`         | `GET /internal/ready`                    | `GET /internal/startup`           |
| Memory Store        | `GET /internal/live`         | `GET /internal/ready` (includes pgvector check) | `GET /internal/startup`  |
| Policy Engine       | `GET /internal/live`         | `GET /internal/ready` (includes cache-loaded check) | `GET /internal/startup` |
| MCP Registry        | `GET /internal/live`         | `GET /internal/ready`                    | `GET /internal/startup`           |
| Cost Aggregator     | `GET /internal/live`         | `GET /internal/ready`                    | `GET /internal/startup`           |
| Identity & Auth     | `GET /internal/live`         | `GET /internal/ready` (includes OIDC check) | `GET /internal/startup`      |
| Orchestration Bus   | `GET /internal/live`         | `GET /internal/ready` (includes broker check) | `GET /internal/startup`    |

Probe response format:

```json
{
  "status": "healthy",
  "version": "2.1.0",
  "checks": {
    "database": "ok",
    "redis": "ok",
    "cache": "ok"
  },
  "timestamp": "2026-02-25T09:00:00Z"
}
```

The readiness probe returns HTTP 200 when the pod is ready to serve traffic and HTTP 503 when it is not. A pod that fails its readiness probe is removed from the Service endpoint list and will not receive traffic until it recovers. The liveness probe returns HTTP 200 when the pod process is alive; a failed liveness probe causes the kubelet to restart the container.

### 10.3 Expected Metrics During Healthy Operation

The following metric values are expected from a healthy LAUP deployment serving approximately 200 concurrent developer sessions. Use these as baseline references when investigating anomalies.

| Metric                                | Expected Value         | Alert Threshold       |
|---------------------------------------|------------------------|-----------------------|
| API Gateway p95 response latency      | < 50ms                 | > 150ms               |
| Instruction sync propagation p95      | < 10s                  | > 25s                 |
| Policy evaluation p99 latency         | < 5ms                  | > 8ms                 |
| Semantic search p95 latency           | < 150ms                | > 250ms               |
| Token validation p95 (cache hit)      | < 3ms                  | > 8ms                 |
| Orchestration Bus consumer lag        | 0–50 messages          | > 500 messages        |
| PostgreSQL connection pool utilization| < 50%                  | > 80%                 |
| Redis memory utilization              | < 60%                  | > 85%                 |
| API Gateway CPU utilization           | < 40%                  | > 70% (sustained)     |
| Policy Engine CPU utilization         | < 30%                  | > 70% (sustained)     |

### 10.4 Common Post-Deployment Issues and Fixes

**Pods in CrashLoopBackOff immediately after install.**

Check the pod logs for the specific error:

```bash
kubectl logs -n laup deployment/laup-config-sync-engine --previous
```

The most common cause is an incorrect or unreachable database connection string. Verify the PostgreSQL connection is reachable from within the cluster:

```bash
kubectl run -it --rm debug --image=postgres:15 --restart=Never -n laup \
  -- psql "postgresql://laup:password@your-postgres:5432/laup?sslmode=require" -c "\dt"
```

If the connection fails, check network policies, security groups, and that the database allows connections from the cluster's node CIDR.

**Tool adapters connecting but showing as disconnected in `laup status`.**

The adapter WebSocket connection is being terminated by the ingress. Verify that the ingress controller has the proxy timeout and WebSocket upgrade annotations applied:

```bash
kubectl describe ingress laup -n laup | grep -A5 annotations
```

Ensure `nginx.ingress.kubernetes.io/proxy-read-timeout` is set to a value greater than 60. The default NGINX timeout (60 seconds) terminates WebSocket connections that have been idle for longer than the adapter's 30-second keep-alive interval, which can cause intermittent disconnects that appear as the adapter being connected but not receiving sync updates.

**Policy Engine reports `cache-stale` errors in logs.**

The Policy Engine cannot reach Redis to refresh its policy cache. Verify Redis connectivity:

```bash
kubectl exec -n laup deployment/laup-policy-engine \
  -- redis-cli -u redis://your-redis:6379/0 ping
```

If Redis is reachable but the cache is still stale, check whether the Orchestration Bus is delivering policy invalidation events by monitoring the consumer group lag for the policy cache topic.

**`laup health` shows Vault as sealed after a Vault restart.**

Vault requires manual unsealing after a restart unless you have configured auto-unseal using a cloud KMS. Unseal Vault using your unseal keys:

```bash
vault operator unseal
```

Once Vault is unsealed, LAUP services that depend on Vault (MCP Registry, Identity and Auth) will re-establish their Vault connections within 30 seconds. If services do not reconnect automatically, restart the affected pods:

```bash
kubectl rollout restart deployment/laup-mcp-registry -n laup
kubectl rollout restart deployment/laup-identity-auth -n laup
```

**Memory Store `pgvector extension not found` error on startup.**

The pgvector extension is not installed or not enabled in the LAUP database. Connect to the database as a superuser and install it:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

This requires the `vector` extension to be available in PostgreSQL's extension library. On Amazon RDS, enable pgvector by adding it to the parameter group or using the `rds.force_ssl` parameter as documented in the RDS pgvector setup guide. On GCP Cloud SQL, enable the `google_ml_integration` extension and pgvector via the Cloud Console. After enabling the extension, restart the Memory Store pods.

**Skill Marketplace shows no results but skills exist in the organization.**

The Elasticsearch or OpenSearch index used for skill search may be out of sync. Rebuild the index:

```bash
laup admin skill reindex --org my-org-slug
```

This is a background operation that may take several minutes for large catalogs. The marketplace remains operational with cached results during reindexing.

---

| Document ID  | DOC-401   |
|---|---|
| Version      | 1.0.0     |
| Status       | Draft     |
| Supersedes   | None      |
| Superseded by | —        |
| Review cycle | On any change to platform topology, Helm chart structure, or Phase 2 architecture baseline |
