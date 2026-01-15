# Kind Kubernetes Cluster Setup

This repository contains a minimal **kind (Kubernetes in Docker)** cluster configuration
for small projects and learning purposes.

## Cluster Topology
- 1 Control Plane
- 3 Worker Nodes
- Port mapping for HTTP (80) and HTTPS (443)

## Prerequisites
- Docker
- kind
- kubectl

## Create Cluster
```bash
kind create cluster --config config.yml


## Delete Cluster
```bash
kind delete cluster
