---
name: Bug Report
about: Create a report to help us improve
title: '[BUG] '
labels: bug
assignees: ''
---

## Bug Description

A clear and concise description of what the bug is.

## Affected Component

Which component is affected?
- [ ] Control Plane (istiod)
- [ ] Ingress Gateway
- [ ] Egress Gateway
- [ ] Traffic Management (VirtualService, DestinationRule, Gateway)
- [ ] Security (PeerAuthentication, AuthorizationPolicy, RequestAuthentication)
- [ ] Observability (Prometheus, Grafana, Kiali, Jaeger)
- [ ] Ambient Mode (ztunnel, waypoint)
- [ ] Multi-cluster
- [ ] Wasm Plugins
- [ ] Kubernetes Manifests
- [ ] Helm Values

## Steps to Reproduce

1. Deploy the configuration
2. Send traffic
3. Observe the issue

## Expected Behavior

A clear and concise description of what you expected to happen.

## Actual Behavior

A clear and concise description of what actually happened.

## Environment

- **Istio Version**: [e.g., 1.22.0]
- **Kubernetes Version**: [e.g., 1.28.3]
- **Deployment Method**: [istioctl/Helm/Operator/Manifests]
- **CNIs**: [e.g., Calico, Cilium, Kindnet]
- **OS**: [e.g., Ubuntu 22.04]

## Logs/Output

```bash
# Paste relevant logs here
# istioctl analyze output
# istioctl proxy-config output
```

## Additional Context

Add any other context about the problem here.

## Possible Solution

If you have suggestions for a fix, please describe them here.