# MSOC — Repository Charter

## Mission
Group-wide security operations, monitoring, threat response and protection for Metadusk.

## Portfolio
Security operations and continuous monitoring; incident response; threat intelligence; cloud and infrastructure security; application, API and network security; DDoS and abuse prevention; data protection and encryption governance; vulnerability management and security testing; security audits and compliance monitoring; security policy, risk management and fraud/abuse protection; managed security services. Named products: Metadusk DataSafe, Metadusk Security Monitoring, Metadusk Threat Intelligence and Metadusk Vulnerability Manager.

## Boundaries
MSOC owns group-wide security operations, detection, response and governance. Product divisions remain responsible for secure design, code quality, patching and remediation in their own systems. MIVC owns identity, MAS authentication, MCS cloud infrastructure and Network Services its connectivity/edge products.

## Planned layout
- `docs/`: security policies, response playbooks, detection catalogue and governance.
- `playbooks/`: reviewed incident procedures (templates only until approved).
- `detections/`: versioned detection content after source and validation are established.
- `integrations/`: approved security-tool integrations.
- `tests/`: detection validation, simulation, integration and control tests.
- `.github/`: governance and CI.

## Safety and authorization
Repository setup authorizes no scanning, exploitation, active monitoring, credential collection, external notification or production security action. Operational actions require explicit scope, owner, authorization, change window and rollback. Never commit secrets, customer logs or sensitive incident evidence.

## Quality
Future tests should cover detection unit tests, event-schema validation, false-positive/negative review, sanitized fixtures, access controls, auditability, tabletop exercises and controlled purple-team validation. Offensive testing requires separate authorization.
