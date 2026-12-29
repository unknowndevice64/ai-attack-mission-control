# Roadmap

## Phase 1 — Foundation
- [x] Project overview and contribution model
- [x] Visual mission dashboard
- [x] Mission 001: SSRF / OAST callback detection draft
- [x] Starter OAST indicator list with dual-use warning
- [x] Example WAF signal and egress/SOC guidance
- [ ] Validate syntax against specific supported WAF versions
- [ ] Add sample event fixtures and reproducible tests

## Phase 2 — AI application and agent security
- [ ] Prompt injection and untrusted-input boundaries
- [ ] Agent tool permissions and human approval gates
- [ ] MCP server trust and supply-chain controls
- [ ] Secret exposure and credential-handling checks

## Phase 3 — Cloud and identity
- [ ] Workload identity and least-privilege checks
- [ ] Metadata endpoint hardening by cloud provider
- [ ] CI/CD tokens, federation and artifact provenance
- [ ] Container and Kubernetes egress examples

## Phase 4 — Detection engineering
- [ ] Platform-specific SIEM detections with sample events
- [ ] False-positive tuning packs and test fixtures
- [ ] Indicator provenance and lifecycle format
- [ ] Release notes, automated linting and review dates

## How to prioritize

Open an issue with the threat, target platform, control objective, available evidence, and how success can be tested. Priority favors broad defensive value, reproducibility, provenance, and manageable false-positive risk.
