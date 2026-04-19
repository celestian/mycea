# Architecture

This document describes how Mycea is structured, what each component does, and why key design decisions were made the way they were.

---

## Overview

A Mycea instance has three layers: a **VPN Gateway** (public VPS), a **Cortex node** (private CPU server), and one or more **GPU nodes**. The VPN Gateway is the only machine with a public IP — it runs WireGuard and acts as the entry point into the private network. Everything else is invisible from the internet.

The Cortex is the control plane: it handles identity, certificates, model orchestration, and exposes all user-facing APIs. GPU nodes run the models. All communication between members, the Cortex, and GPU nodes flows through the WireGuard tunnel.

```
  Internet
     │
     │  (only open port: WireGuard UDP)
     ▼
┌─────────────┐
│ VPN Gateway │   public VPS — WireGuard server only
│  (capella)  │   managed manually via SSH
└──────┬──────┘
       │
       │  [ WireGuard private network 10.10.0.0/24 ]
       │
       ├─────────────────────┬─────────────────────┐
       │                     │                     │
┌──────┴──────┐       ┌──────┴──────┐       ┌──────┴──────┐
│ Cortex Node │       │  GPU Node   │       │  GPU Node   │
│  (mintaka)  │       │  (procyon)  │       │  (future)   │
└──────┬──────┘       └─────────────┘       └─────────────┘
       │
┌──────┴────────────────┐
│    Cortex Services    │
│                       │
│  Step-CA              │  ← certificate authority (systemd)
│  Zitadel (IdP)        │  ← identity provider
│  Cortex API           │  ← control & user APIs
│  LiteLLM Proxy        │  ← inference gateway
│  Gitea                │  ← workflow definitions
│  Traefik              │  ← TLS termination
│  Prometheus + Loki    │  ← observability
└───────────────────────┘
```

---

## Components

### VPN Gateway

A lightweight public VPS running only WireGuard. It has a stable public IP and a single open UDP port. Its sole job is to route encrypted traffic between cluster members — it holds no data, runs no services, and has no knowledge of what flows through it.

The VPN Gateway is managed manually via SSH. It is intentionally kept simple: the less it does, the less can go wrong. WireGuard peer configuration (adding members, revoking access) is an admin operation done directly on the gateway.

### Step-CA

The certificate authority for the entire cluster. Issues TLS certificates for all internal services and Docker daemon TLS on GPU nodes. Runs as a **systemd service** (not Docker) because it must be available before Docker starts — running the CA inside Docker creates a boot dependency deadlock.

All other services get their certificates via ACME from Step-CA. Traefik handles automatic renewal.

### Zitadel (IdP)

Identity provider for the cluster. Handles Discord OAuth2 login, issues JWTs, manages RBAC roles (`admin`, `member`). Every Cortex API endpoint validates tokens against Zitadel.

### Cortex API

The main backend, written in Python with FastAPI and PydanticAI. It is the operational core of the cluster — it replaces what would otherwise be manual SSH and CLI scripts.

Responsibilities:

- **Enrollment** — when a new member or GPU node joins, the Cortex API generates their WireGuard peer configuration, issues certificates via Step-CA, and records them in the database. The admin then applies the WireGuard peer to the VPN Gateway manually.
- **Token management** — issues and revokes API tokens scoped to specific services
- **Model management** — instructs GPU nodes to load or unload models via Docker over TLS; tracks which models are currently available
- **GPU node registry** — maintains the list of enrolled nodes, their capabilities (VRAM, architecture), and current status
- **Usage tracking** — logs token consumption per user per service; used to show cost savings vs. cloud providers

### LiteLLM Proxy

Sits between users and the GPU nodes. Provides a single OpenAI-compatible endpoint regardless of how many GPU nodes are in the cluster or which model is running where. Users configure their tools (opencode, API clients) once and the proxy handles routing.

Authentication is enforced at this layer — every request requires a valid API token issued by the Cortex API.

### Inference on GPU nodes

GPU nodes run **vLLM** for model serving. The Cortex API manages model lifecycle over Docker TLS — it can pull, start, and stop model containers without SSH access. vLLM exposes an OpenAI-compatible API locally; LiteLLM Proxy aggregates these into a single endpoint.

### Agentic Realtime Engine

A set of PydanticAI agents exposed as API endpoints for interactive use. Designed for workflows where a user or tool is waiting for a response — typically seconds to a few minutes. Can be called directly or used as a tool from coding agents like opencode.

Workflow definitions live in Gitea as code. A push to the repository triggers CI validation and syncs the catalog into the runtime database.

### Agentic Workflow Engine

Asynchronous job queue for long-running pipelines — document processing, batch translation, evaluations, MLOps runs. Users submit a job and receive a result via webhook or polling. Built on the same PydanticAI agents as the Realtime Engine, with added persistence, retry logic, and checkpointing.

### Gitea

Local Git server running on the Cortex node. Hosts workflow definitions and cluster configuration. CI pipelines (Woodpecker or Gitea Actions) validate and deploy changes automatically. The cluster has no dependency on GitHub or any external service.

### Observability

Prometheus scrapes metrics from all services and GPU nodes (GPU utilization, VRAM usage, token throughput, queue depth). Loki aggregates logs. Grafana provides dashboards. OpenTelemetry traces flow through the Realtime and Workflow engines.

---

## Data model

The Cortex API database is the runtime source of truth for cluster state. Workflow definitions are sourced from Git and cached in the database on deploy.

```
nodes          (id, hostname, role, vpn_ip, gpu_vram_gb, status)
members        (id, discord_id, username, role, enrolled_at)
api_tokens     (id, member_id, token_hash, scopes, last_used_at)
models         (id, name, hf_handle, quantization, node_id, status)
usage_log      (id, member_id, service, tokens_in, tokens_out, ts)
workflows      (id, name, description, engine, definition, active)
jobs           (id, workflow_id, member_id, status, result, ts)
```

---

## Key design decisions

**VPN Gateway is intentionally dumb.** The gateway runs WireGuard and nothing else. Keeping it minimal reduces the attack surface and means its configuration rarely changes. Adding or removing a peer is the only regular operation.

**No Kubernetes.** The operational complexity of Kubernetes is not justified for a cluster of 2–5 nodes managed by people who trust each other. Docker Compose on each node, orchestrated by the Cortex API over Docker TLS, is sufficient and significantly easier to reason about and debug.

**No public endpoints beyond the VPN Gateway.** Every service — including the Cortex API and the enrollment portal — is only reachable inside the WireGuard network. A new member must first get a WireGuard config before they can access anything else.

**Git as source of truth for workflow definitions.** Workflow logic is code — it should be reviewed, versioned, and rolled back like code. The runtime database holds a snapshot of what is currently deployed, not the authoritative definition.

**Step-CA over Let's Encrypt.** The cluster is air-gapped by design. An internal CA gives full control over certificate issuance, including Docker TLS and short-lived tokens for service-to-service auth, without any dependency on external ACME endpoints.

**One Cortex per Mycea instance.** Distributed control planes add significant complexity. A single Cortex is a clear single point of failure, and that is an acceptable tradeoff for a private cluster. High availability for the Cortex is not a current goal.

**LiteLLM as the inference abstraction layer.** GPU nodes, quantization formats, and model families will change. LiteLLM provides a stable OpenAI-compatible interface that insulates users and agents from those changes. Swapping a model or moving it to a different node requires no client-side changes.

---

## What Mycea does not do

- Automated WireGuard peer management on the VPN Gateway — this is a manual admin operation by design
- Multi-cluster federation between independent Mycea instances
- Public multi-tenant access
- Kubernetes or container orchestration beyond Docker Compose
- Cloud bursting or hybrid cloud inference