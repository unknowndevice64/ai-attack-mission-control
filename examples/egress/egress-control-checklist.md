# Egress-control checklist for SSRF defense

Use this checklist to review EC2, VM, Kubernetes, container, and application workloads. Cloud network services differ; a NAT gateway alone is not a domain-aware security filter.

## Policy
- [ ] Inventory workloads that fetch user-supplied URLs, webhooks, images, documents, avatars, feeds, or remote resources.
- [ ] Route outbound traffic through approved firewall, proxy, or egress gateway controls where feasible.
- [ ] Default-deny destinations and ports not required by the workload where operationally practical.
- [ ] Restrict access to loopback, private, link-local, multicast, reserved, and cloud-metadata destinations unless explicitly required.
- [ ] Apply controls to IPv4 and IPv6.
- [ ] Restrict DNS to approved resolvers and log queries.
- [ ] Validate resolved addresses at connection time and re-check redirects.
- [ ] Keep narrow, owner-approved exceptions with expiry/review dates.

## Telemetry
- [ ] Capture DNS resolver logs, proxy logs, firewall flow logs, and workload identity.
- [ ] Correlate inbound request IDs with outbound destinations where possible.
- [ ] Alert on new/unusual destinations from URL-fetching workloads.
- [ ] Review access attempts to metadata and internal management APIs.

## Validation and operations
- [ ] Test expected application integrations in staging.
- [ ] Safely verify that prohibited destinations are denied.
- [ ] Test DNS rebinding and redirect behavior in an authorized lab.
- [ ] Document alert ownership, exception process, rollback and maintenance windows.
- [ ] Revalidate after network, container, or application changes.
