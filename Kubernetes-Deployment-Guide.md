# Kubernetes Deployment Guide

## Cluster Info

| Property | Value |
|----------|-------|
| Cluster Name | scbe-aethermoore-cluster |
| Region | us-central1 |
| Type | GKE Autopilot |
| Project | Main Project Izack |
| Billing | $0 spend (free tier cluster fee covered) |

## Deployment: scbe-aethermoore

| Property | Value |
|----------|-------|
| Image | python:3.11-slim |
| Command | python -m http.server 8080 |
| Replicas | 3 (default) |
| Namespace | default |
| Labels | app=scbe-aethermoore |
| Service Type | ClusterIP |
| Port | 80 -> 8080 (TCP) |
| Env | APP_NAME=scbe-aethermoore |

## Architecture

```
Internet
  |
  v
GKE Autopilot Cluster (us-central1)
  |
  +-- Service: scbe-aethermoore (ClusterIP:80)
  |     |
  |     +-- Pod 1 (python:3.11-slim :8080)
  |     +-- Pod 2 (python:3.11-slim :8080)
  |     +-- Pod 3 (python:3.11-slim :8080)
  |
  +-- Future: Upgrade to LoadBalancer for external access
  +-- Future: Custom SCBE-Aethermoore container image
```

## Cost Breakdown

- Cluster management fee: ~$2.40/day ($74.40/mo)
- GKE Autopilot free tier: $74.40/mo credit covers cluster fee
- Compute: Pay per pod resource usage
- Estimated daily cost: < $1/day for test workloads

## Next Steps

1. Build custom Docker image with SCBE-Aethermoore AI system
2. Push to Google Artifact Registry
3. Update deployment to use custom image
4. Add health checks and readiness probes
5. Set up Ingress for external HTTPS access
6. Connect to HuggingFace data centers for model serving
7. Add auto-scaling policies

## Related Resources

- [Refined Workflow Architecture](Refined-Workflow-Architecture)
- [GCP Console](https://console.cloud.google.com/kubernetes/clusters)
- [Project Tracker](https://docs.google.com/spreadsheets/d/1DhHZ15lrIL5UIUR4Y8i3eEzN88xSV2ayZCPf_3AbF94)