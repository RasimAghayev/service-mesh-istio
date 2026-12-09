# Contributing to service-mesh-istio

Thank you for your interest in contributing to service-mesh-istio! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/service-mesh-istio.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/service-mesh-istio.git
cd service-mesh-istio

# Install tools
# istioctl, Helm, kubectl, kustomize
```

## Code Standards

### Configuration Style Guide

- Use YAML for all Istio resources
- Follow Istio best practices
- Use consistent naming conventions
- Document all policies with examples
- Version control all CRDs

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New policy, gateway, or configuration
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add mTLS STRICT PeerAuthentication`

### Testing

- Validate with `istioctl analyze`
- Test in Kubernetes cluster
- Verify sidecar injection
- Test traffic management policies
- Validate security policies

### Documentation

- Document all traffic management rules
- Document security policies with examples
- Update README.md for new features
- Include Istio version compatibility

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Validate all configs with istioctl
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include Istio version
- Include relevant config snippets
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.