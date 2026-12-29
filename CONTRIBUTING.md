# Contributing

Thank you for helping improve AI Attack Mission Control.

## Good contributions

- WAF, reverse-proxy, egress firewall, cloud-network and SIEM control examples.
- Reproducible validation steps and expected telemetry.
- False-positive / false-negative notes.
- Vendor-advisory links and dated, attributable indicators.
- Hardening guidance and rollback steps.

## Required details

1. **Threat and control objective:** what behavior should be prevented or detected?
2. **Environment:** product, version, OS, relevant configuration and dependencies.
3. **Implementation:** complete example with required variables and prerequisites.
4. **Validation:** safe test procedure and expected decision/log output.
5. **Limitations:** known bypasses, false positives, assumptions and coverage gaps.
6. **Rollback:** how to disable or revert safely.
7. **Provenance:** source links, confidence, and last-reviewed date.

## Indicator hygiene

- Prefer exact domain boundaries; avoid substring-only matching.
- Distinguish malicious infrastructure from dual-use OAST, webhook, tunnelling and DNS-alias services.
- Include source, confidence and review date when available.
- Never state that a domain is malicious solely because it belongs to a testing service.
- Do not publish secrets, personal data, private victim details or unverified attribution.

## Safe testing

Use isolated labs or explicitly authorized environments. Contributions should focus on prevention, detection, validation and remediation. Do not submit instructions intended to compromise third-party systems.

## Pull request checklist

- [ ] Tested in a non-production environment.
- [ ] Product/version and dependencies documented.
- [ ] False positives and operational risks documented.
- [ ] Source and review date included for indicators.
- [ ] No secrets or sensitive environment details included.
- [ ] Rollback or disablement steps included.
