# Kubernetes Homelab (Personal Lab / Self-Directed)

**Author:** Nicholas O'Rourke
**Environment:** Local k3s cluster via Rancher Desktop on macOS (Apple M4 Pro arm64, 24 GB RAM)
**Purpose:** Hands-on, self-directed Systems Engineering and Cloud Native practice. Contains zero employer, client, or production data.

## Completed Labs
- **Lab 01 — Hello Kubernetes (`labs/lab-01-hello/`):** Deployed a containerized `nginx` workload into a dedicated `hello-lab` namespace with a ClusterIP Service, verified logs, scaled replicas, and validated local access via port-forwarding.
- **Lab 02 — Troubleshooting Practice (`labs/lab-02-troubleshooting/`):** Intentionally triggered `ImagePullBackOff`, diagnosed root cause using `kubectl describe pod` and cluster events, patched the manifest, and verified rollout recovery.
- **Lab 03 — ConfigMap Volume Mount (`labs/lab-03-configmap/`):** Decoupled static web assets from container images by mounting custom HTML into an `nginx` Deployment via Kubernetes ConfigMap.

## Tools Used
Homebrew, Git, GitHub CLI (`gh`), Rancher Desktop (k3s), `kubectl`, Helm.
