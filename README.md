<div align="center">

<img src="assets/mission-control-banner.svg" alt="AI Attack Mission Control" width="100%" />

# AI Attack Mission Control

**Real attack patterns. Practical defensive controls. Validation before production.**

A community-driven library for security, SRE, SOC, cloud and application teams to turn observed attack patterns into controls they can assess, test and adapt.

[📊 Live Visual Dashboard](https://unknowndevice64.github.io/test-repo/) · [Dashboard source](docs/index.html) · [🛡️ Start with SSRF](controls/ssrf/README.md) · [🤝 Contribute](CONTRIBUTING.md)

![Status](https://img.shields.io/badge/status-community%20draft-2563eb?style=flat-square)
![Scope](https://img.shields.io/badge/focus-defensive%20security-0f766e?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-16a34a?style=flat-square)

</div>

---

## The mission

Security advice is easy to publish. Controls that teams can safely validate and operate are harder. This project focuses on practical implementation: **what to protect, where to enforce it, how to detect failures, how to test it, and how to roll it back.**

## Mission board

| Mission | Objective | Layers | Status |
|---|---|---|---|
| **001 · SSRF & OAST callbacks** | Prevent unsafe server-side requests; detect unexpected callbacks | App validation · WAF · Egress · SOC | **Draft available** |
| 002 · Prompt injection & agent abuse | Constrain untrusted instructions and risky agent actions | Runtime · Identity · Approvals · Telemetry | Planned |
| 003 · Malicious outbound traffic | Detect tunnelling, unusual DNS and unapproved egress | DNS · Proxy · Firewall · SIEM | Planned |
| 004 · Secrets & identity exposure | Reduce token exposure and excessive privileges | Vault · Workload identity · Endpoint · CI/CD | Planned |
| 005 · Detection rules that survive automation | Correlate behavior with testable detections | SIEM · EDR · Cloud audit · Tests | Planned |

## Start here: SSRF and callback detection

The first mission shows why one WAF signature is not enough. Combine application-side URL validation, normalized Layer 7 inspection, outbound network restrictions, and SOC correlation.

- [Read the SSRF control guide](controls/ssrf/README.md)
- [Review the OAST/callback indicator starter list](indicators/oast-callback-domains.txt)
- [Inspect the illustrative ModSecurity detection example](examples/waf/modsecurity-oast.example.conf)
- [Apply the egress-control checklist](examples/egress/egress-control-checklist.md)
- [Review SOC correlation guidance](detections/soc-correlation.md)

> **Important:** an OAST-domain match is a detection signal, not proof of SSRF or compromise. Many callback, webhook, tunnelling and DNS-alias services have legitimate uses. Do not blindly block broad domains. Validate every rule in staging and tune against your environment.

## Principles

- **Defense in depth:** application destination validation is primary; WAF, egress and SOC controls are supporting layers.
- **Evidence first:** include source links, confidence and review dates for indicators.
- **Test before enforcing:** start in log-only mode, measure false positives, and document rollback.
- **Portable guidance:** separate the control objective from vendor-specific syntax.
- **Honest limitations:** describe what a rule catches, misses, and cannot prove.

## Contribute

Security engineers, SREs, SOC analysts, application-security specialists and cloud teams are welcome. Useful contributions include tested rules, new platform implementations, false-positive notes, validated indicators and rollback steps.

See [CONTRIBUTING.md](CONTRIBUTING.md), the [roadmap](ROADMAP.md), and the [security policy](SECURITY.md).

## Status and license

This is an early community project. Examples are defensive starting points—not drop-in production policies for every environment. Validate syntax against your vendor and product version. Documentation and examples are under the [MIT License](LICENSE), unless noted otherwise.
