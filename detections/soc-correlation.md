# SOC detection: correlate SSRF signals

## Candidate detection logic

Raise a candidate alert when suspicious inbound URL-fetching input is followed by DNS resolution or an outbound connection from the same application/workload to an unexpected destination.

Correlate:
- WAF match, request ID, route, source and timestamp.
- Application outbound request logs and workload identity.
- DNS resolver query and response.
- Proxy/firewall/NAT/cloud-flow telemetry.
- Endpoint/process identity where available.
- Destination reputation, approved integration list and asset criticality.

## Suggested enrichment

- Workload / pod / instance ID
- Application route and request ID
- Hostname and resolved IP, including IPv6
- Destination port and protocol
- Source of the request and authentication context
- Whether redirects were followed
- Whether metadata or private/internal ranges were targeted
- Whether the destination is an approved scanner, webhook, bug bounty, or testing service

## Triage

1. Check if the activity came from authorized testing or a documented integration.
2. Confirm whether the application initiated an outbound connection, not just whether a URL appeared in the request.
3. Determine whether the destination resolved to a private, link-local, metadata, or other restricted range.
4. Review the application's URL-validation and redirect behavior.
5. Preserve relevant logs and follow incident response if unauthorized access is plausible.

## Limitations

- OAST and tunnelling services have legitimate uses.
- Domain matching misses custom infrastructure and IP-literal destinations.
- A DNS lookup does not prove that an HTTP request succeeded.
- A callback does not automatically prove sensitive data was accessed.
- Tune thresholds and correlations using representative baseline traffic.
