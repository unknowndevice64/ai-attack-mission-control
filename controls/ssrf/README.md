# Mission 001 — SSRF and OAST callback detection

**Objective:** prevent applications from reaching attacker-controlled or unauthorized destinations and detect suspicious callback behavior.

**Status:** community draft. Validate against your product, version, and workload before production enforcement.

## Why a WAF rule alone is not enough

Server-Side Request Forgery (SSRF) is an application-side request behavior. A WAF can identify suspicious input, but an application can construct or transform a URL after inspection. The strongest protection is destination validation in the application combined with restricted outbound network access.

OAST (Out-of-Band Application Security Testing) domains help testers detect server callbacks. A match is a signal to investigate, not proof of SSRF or compromise. Many OAST, webhook, tunnelling, DNS-alias, and local-development services have legitimate uses.

## Layer 1 — application URL validation

- Allowlist the schemes, hosts, and ports required by the business feature.
- Parse URLs with a well-tested library; do not make security decisions using string matching alone.
- Resolve A and AAAA records and reject loopback, private, link-local, multicast, reserved, and cloud-metadata destinations unless explicitly required.
- Revalidate the destination at connection time; account for DNS rebinding and time-of-check/time-of-use gaps.
- Revalidate redirect destinations or disable redirects for URL-fetching features.
- Consider user-info syntax, alternate IP representations, encoded characters, IPv4-mapped IPv6 addresses, trailing dots, and parser disagreement.
- Apply strict timeouts, response-size limits, and protocol restrictions.

## Layer 2 — inbound WAF (Layer 7)

Inspect normalized request path, query parameters, and bodies where supported. Normalize relevant encoding before matching and use domain-boundary-aware indicators. Confirm request-body inspection and JSON/form parsing are configured correctly for your WAF.

Start with logging in staging, review matched requests, tune approved integrations, and only then consider blocking. The [illustrative ModSecurity rule](../../examples/waf/modsecurity-oast.example.conf) covers a subset of this list and is not a universal production policy.

## Layer 3 — outbound egress

- Route egress through controlled proxies or firewalls where feasible.
- Restrict outbound DNS to approved resolvers and log queries.
- Block unnecessary access to loopback, private, link-local, metadata, and other prohibited destinations, with documented exceptions.
- Use destination allowlists for workloads that must fetch remote content.
- Monitor unusual DNS lookups, outbound HTTP(S), redirect chains, and connections to OAST/tunnelling services.
- Apply controls to IPv4 and IPv6 and test container-host/CNI or egress-gateway policy.

A NAT gateway alone is not a domain-aware security filter. Pair it with suitable firewall or proxy controls where needed.

## Layer 4 — SOC correlation

Raise a candidate alert when suspicious inbound URL-fetching input is followed by a DNS query or outbound connection from the same workload to an unexpected destination. Correlate WAF request IDs, application outbound logs, DNS resolver, proxy/firewall, and cloud-flow telemetry.

Triage should distinguish approved scanners, bug-bounty tests, webhooks and internal tests from unexpected workload behavior. Verify whether the callback occurred, investigate attempted access to metadata/internal ranges, and preserve relevant telemetry. A DNS query alone does not prove an HTTP request succeeded or that data was accessed.

## Validation checklist

- [ ] Confirm path, query and body inspection are enabled where required.
- [ ] Test URL normalization and exact domain-boundary matching in authorized staging.
- [ ] Confirm WAF matches are logged with request ID and rule ID.
- [ ] Test application validation against prohibited IP ranges after DNS resolution.
- [ ] Test redirects, IPv6 and DNS rebinding safely in a lab.
- [ ] Confirm egress controls prevent access to prohibited destinations.
- [ ] Check approved webhooks, security scanners and internal tests for false positives.
- [ ] Document owner, alert routing, exception process and rollback.

## Starter indicators

See [oast-callback-domains.txt](../../indicators/oast-callback-domains.txt). Review provenance and legitimate business use before blocking. The list is neither exhaustive nor a verified malicious-domain feed.
