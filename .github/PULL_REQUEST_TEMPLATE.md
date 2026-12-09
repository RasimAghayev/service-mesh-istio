## Description

Please include a summary of the changes and the related issue. Please also include relevant motivation and context.

Fixes # (issue)

## Type of Change

- [ ] New traffic management policy
- [ ] New security policy
- [ ] New gateway configuration
- [ ] New observability integration
- [ ] Ambient mode configuration
- [ ] Multi-cluster configuration
- [ ] Wasm plugin
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] Improvement to existing configuration
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Kubernetes manifest update
- [ ] Helm values update
- [ ] IstioOperator profile update
- [ ] Security improvement

## Testing

Please describe the tests you ran to verify your changes:

- [ ] istioctl analyze: `istioctl analyze -f <config>`
- [ ] Dry run install: `istioctl install --dry-run -f <profile>`
- [ ] Kubernetes: `kubectl apply --dry-run=client` or deployed to test cluster
- [ ] Helm: `helm lint` and `helm template`
- [ ] Sidecar injection verified
- [ ] Traffic policies tested with test traffic
- [ ] Security policies validated
- [ ] Multi-cluster connectivity tested (if applicable)

## Checklist

- [ ] My code follows Istio best practices
- [ ] I have performed a self-review of my code
- [ ] I have commented complex configurations
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new validation warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing validations pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] mTLS mode appropriate (STRICT/PERMISSIVE)
- [ ] Authorization policies follow least privilege
- [ ] Gateway TLS configured
- [ ] RBAC updated if needed

## Screenshots (if applicable)

## Additional Notes