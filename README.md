# Mycea

Mycea is a self-hosted platform for running AI workloads on hardware you own and trust.
It lets a small group of people — a team, a household, a community — pool their GPU nodes
into a shared cluster, run large language models locally, and build agentic workflows without
depending on cloud providers. Every Mycea instance is autonomous: a Cortex node handles
identity, certificates, VPN provisioning, and model orchestration, while members connect
their GPU nodes and consume inference and workflow APIs over a private WireGuard network.

The project is opinionated about simplicity. There is no Kubernetes, no multi-cluster federation,
no public endpoints. A new member joins by enrolling their nodes into the cluster — they get
a WireGuard config, an API token, and access to whatever models the cluster is currently running.
Agentic workflows are defined as code, versioned in Git, and executed either interactively or as
long-running batch jobs. The goal is a platform where the cost is electricity, the data stays
yours, and the tooling gets out of the way.