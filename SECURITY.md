# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in the service mesh configuration, please report it responsibly.

### How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please email us at **security@rasimaghayev.com** with:

1. Description of the vulnerability
2. Affected component(s)
3. Steps to reproduce
4. Potential impact
5. Any suggested fixes

We will acknowledge receipt within 48 hours and provide a more detailed response within 7 days.

### Disclosure Process

1. Vulnerability reported privately
2. We validate and assess the impact
3. We develop and test a fix
4. We release updated configurations
5. We publicly disclose after users have time to upgrade

## Security Best Practices for Service Mesh

- Enable mTLS STRICT mode mesh-wide
- Use AuthorizationPolicy for service-to-service auth
- Validate JWT with RequestAuthentication
- Rotate certificates regularly (cert-manager)
- Use external CA for production (Vault, Venafi)
- Restrict egress traffic with EgressGateway
- Enable audit logging
- Secure Kiali/Grafana/Jaeger access
- Use ambient mode for zero-trust without sidecars
- Regular security scans with istioctl analyze

## Scope

This security policy applies to all configurations, policies, and manifests in this repository.