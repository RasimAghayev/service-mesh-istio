# service-mesh-istio

A comprehensive Istio service mesh configuration with traffic management, security, observability, and multi-cluster support.

## Features

- Istio control plane (istiod) deployment
- Ingress/Egress gateway configurations
- Traffic management (VirtualService, DestinationRule, Gateway)
- Security (PeerAuthentication, AuthorizationPolicy, RequestAuthentication)
- Observability (Prometheus, Grafana, Kiali, Jaeger, Zipkin)
- Multi-cluster mesh (primary-remote, multi-primary)
- Sidecar injection (automatic and manual)
- Ambient mode support (Istio 1.20+)
- Wasm plugin extensions
- GitOps ready (ArgoCD, Flux)

## Structure

```
.
├── control-plane/           # Istio control plane configs
│   ├── istio-operator/      # IstioOperator resources
│   ├── profiles/            # Installation profiles
│   │   ├── default.yaml
│   │   ├── minimal.yaml
│   │   ├── openshift.yaml
│   │   └── ambient.yaml
│   └── revisions/           # Canary revisions
├── gateways/                # Gateway configurations
│   ├── ingress/             # Ingress gateways
│   │   ├── main-gateway.yaml
│   │   ├── tls-gateway.yaml
│   │   └── multicluster-gateway.yaml
│   └── egress/              # Egress gateways
│       └── egress-gateway.yaml
├── traffic/                 # Traffic management
│   ├── virtualservices/     # VirtualService resources
│   ├── destinationrules/    # DestinationRule resources
│   ├── gateways/            # Gateway resources
│   ├── serviceentries/      # ServiceEntry resources
│   ├── workloadentries/     # WorkloadEntry resources
│   └── envoyfilters/        # EnvoyFilter resources
├── security/                # Security policies
│   ├── peerauthentication/  # PeerAuthentication (mTLS)
│   ├── authorizationpolicy/ # AuthorizationPolicy (RBAC)
│   ├── requestauthentication/ # RequestAuthentication (JWT)
│   └── workloads/           # Workload-specific policies
├── observability/           # Observability integrations
│   ├── prometheus/          # Prometheus rules/ServiceMonitors
│   ├── grafana/             # Grafana dashboards
│   ├── kiali/               # Kiali configuration
│   ├── jaeger/              # Jaeger integration
│   └── zipkin/              # Zipkin integration
├── ambient/                 # Ambient mode (ztunnel, waypoint)
│   ├── waypoints/           # Waypoint proxies
│   └── ztunnel/             # zTunnel config
├── multicluster/            # Multi-cluster configurations
│   ├── primary/             # Primary cluster
│   ├── remote/              # Remote clusters
│   └── eastwest/            # East-West gateway
├── wasm/                    # Wasm plugins
│   ├── plugins/             # Plugin source
│   └── extensions/          # Extension configs
├── kubernetes/              # Kubernetes manifests
│   ├── base/                # Base resources
│   ├── overlays/            # Environment overlays
│   └── operator/            # Istio Operator
├── helm/                    # Helm charts
│   ├── istio/               # Istio chart values
│   ├── ingress-gateway/     # Ingress gateway values
│   └── egress-gateway/      # Egress gateway values
├── tests/                   # Integration tests
└── docs/                    # Documentation
```

## Quick Start

### Install Istio (istioctl)

```bash
# Download istioctl
curl -L https://istio.io/downloadIstio | sh -
export PATH=$PATH:./istio-1.22.0/bin

# Install with default profile
istioctl install --set profile=default -y

# Install with custom profile
istioctl install -f control-plane/profiles/default.yaml -y
```

### Install Istio (Helm)

```bash
# Add Istio repo
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update

# Install base
helm install istio-base istio/base -n istio-system --create-namespace

# Install control plane
helm install istiod istio/istiod -n istio-system -f helm/istio/values.yaml

# Install ingress gateway
helm install istio-ingress istio/gateway -n istio-ingress --create-namespace -f helm/ingress-gateway/values.yaml
```

### Install Istio (Operator)

```bash
# Install Istio Operator
kubectl apply -k kubernetes/operator/

# Create IstioOperator resource
kubectl apply -f control-plane/istio-operator/istiooperator.yaml
```

### Enable Sidecar Injection

```bash
# Automatic (namespace label)
kubectl label namespace default istio-injection=enabled

# Manual (pod annotation)
# sidecar.istio.io/inject: "true"
```

## Components

| Component | Version | Description |
|-----------|---------|-------------|
| Istio | 1.22+ | Service mesh control plane |
| Istio Operator | 1.22+ | Kubernetes operator |
| Ingress Gateway | 1.22+ | North-south traffic |
| Egress Gateway | 1.22+ | South-north traffic |
| Kiali | 1.77+ | Service mesh console |
| Prometheus | 2.47+ | Metrics collection |
| Grafana | 10.2+ | Visualization |
| Jaeger | 1.53+ | Distributed tracing |

## Traffic Management Examples

```yaml
# VirtualService - Canary deployment
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: myapp
spec:
  hosts: ["myapp"]
  http:
  - route:
    - destination:
        host: myapp
        subset: v1
      weight: 90
    - destination:
        host: myapp
        subset: v2
      weight: 10

# DestinationRule - Load balancing
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: myapp
spec:
  host: myapp
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

## Security Examples

```yaml
# PeerAuthentication - mTLS STRICT
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
spec:
  mtls:
    mode: STRICT

# AuthorizationPolicy - Service-to-service
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: myapp-authz
spec:
  selector:
    matchLabels:
      app: myapp
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/frontend"]
```

## Development

### Prerequisites

- Kubernetes 1.28+
- istioctl 1.22+
- Helm 3.12+
- kubectl
- kustomize

### Validation

```bash
# Validate Istio config
istioctl analyze -f traffic/

# Validate manifests
istioctl install --dry-run -f control-plane/profiles/default.yaml

# Check sidecar injection
istioctl kube-inject -f deployment.yaml

# Validate authorization policies
istioctl analyze -f security/

# Test connectivity
istioctl proxy-config routes <pod> -n <namespace>
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.