# Security, privacy and compliance in design

Last reviewed: December 2026.

Open this when a design or review touches identity, permissions, sensitive data, tenants, money, public exposure, dependencies or AI agents.

## Decision table

| Need | Default | Choose otherwise when |
|---|---|---|
| Web login | Server session or BFF + OIDC | Native or third-party clients need tokens |
| Third-party API access | OAuth code + PKCE | High value: add DPoP or mTLS binding |
| Human credentials | Passkeys or SSO | Legacy: password + MFA |
| Service to service | Workload identity + mTLS + policy | No mTLS: short-lived tokens |
| Permissions | RBAC | Context: ABAC. Sharing: ReBAC |
| Sensitive fields | Envelope encryption | Key control: customer-held keys |
| Long-lived secrecy | Hybrid ML-KEM | Peer lacks support: record the gap |
| Multi-tenant | Shared tables + row-level security | Regulated or huge tenant: own database |
| Erasure vs. append-only | Pseudonym + identity map | PII in the log: crypto-shredding |
| Cards | Processor-hosted fields | Own vault only if forced |
| Money retries | Idempotency key + ledger | Cross-system: outbox, reconciliation |
| Volumetric DDoS | Anycast edge, hidden origin | Non-HTTP: network-layer scrubbing |
| Agent with tools | Least privilege + approvals | Untrusted input near secrets: split roles |

## Changed since the 2017 primer

Its encrypt, sanitize and least-privilege advice is now only hygiene. New:

- Threat models; identity and authorization architecture; zero trust.
- Key management and post-quantum migration.
- Privacy law as a storage constraint.
- Large-scale abuse, supply chain, AI agents.
- Money correctness and audit trails.

## Threat modeling

Ask: what are we building, what can go wrong, what will we do, did we do well. Draw data flows and mark trust boundaries (internet/edge, service/database, tenant/tenant, you/vendor, model/tool executor). Walk each with STRIDE: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege. Every crossing needs authentication, authorization and validation.

- **Use when:** before picking controls; 2-3 minutes in an interview.
- **Cost / failure:** exhaustive passes become shelfware, so rank by risk. STRIDE misses business-logic abuse, so ask how a paying, malicious user would attack.
- **Alternative:** a short abuse-case list for small changes.

## Identity and tokens

**OAuth and OIDC.** OAuth delegates API access; OIDC authenticates users. An access token does not prove who the user is. Per RFC 9700: PKCE for public clients, exact redirect URI match, no password grant, avoid implicit, rotate or sender-constrain public-client refresh tokens, restrict audience. *Cost:* token lifecycle and a critical authorization server. *Alternative:* plain sessions for one first-party app; buy the server unless identity is your product.

**Backend-for-Frontend (BFF).** Tokens stay server-side; the browser holds an `HttpOnly; Secure; SameSite` cookie. The browser-apps BCP (RFC 10017) ranks it above a token-mediating backend and a pure browser client. *Cost:* a server tier on the request path and CSRF defense. *Alternative:* browser-held tokens for low-risk apps, accepting that injected script can use them.

**Sessions vs. JWT.** An opaque session costs a store lookup and revokes instantly. A signed JWT verifies locally but is hard to revoke and carries stale claims. Hybrid: short access token plus rotating refresh token, where reuse of an old one revokes the family. *Failure:* retries look like theft, so allow a short grace window.

**JWT validation (RFC 8725).** Allowlist algorithms, one per key (blocks `alg: none` and RSA/HMAC confusion); check `iss`, `aud`, expiry; type tokens explicitly; treat `kid` as untrusted; allowlist `jku`/`x5u`. *Cost:* easy to get wrong, so share one library.

**Sender-constrained tokens.** DPoP (RFC 9449) or mTLS binding ties a token to a client key, so theft alone is useless. Use for payment and admin APIs. *Cost:* client key handling; DPoP replay tracking is hard across stateless servers. *Alternative:* short, narrow bearer tokens.

**Passkeys (WebAuthn).** Phishing-resistant public-key credentials; synced ones are convenient, device-bound ones higher assurance. *Cost:* account recovery becomes the weak link, so design device loss and step-up. *Alternative:* federated SSO, or password plus strong MFA.

## Authorization

| Model | Good for | Cost / weakness |
|---|---|---|
| RBAC (roles) | Admin rights; auditable | Weak per object; role explosion |
| ABAC (attribute policy, e.g. OPA, Cedar) | Time, location, risk rules | Harder to reason about |
| ReBAC (relationship graph) | Sharing, hierarchy, "who can access X" | A new data system to run |

Enforce server-side on each object and field where data is read; a route check at the gateway is not enough.

**ReBAC and the "new enemy" problem.** Google's Zanzibar is the reference design. Checking against stale permissions can let a just-revoked user see content written after revocation. Fix: store a consistency token (zookie) with the content version and require checks at least that fresh. ReBAC systems can add conditions for attribute rules.

- **Use when:** nesting, sharing or reverse lookups.
- **Cost / failure:** the authorization service is tier-0: replicate, fail closed, cache with bounded staleness. Migration means backfilling relationships and preventing dual-write drift.
- **Alternative:** ACL tables in the application database, updated transactionally.

## Service identity and zero trust

**Workload identity.** Short-lived, auto-rotated identity per workload instead of shared static keys: cloud IAM roles, OIDC federation for CI, or SPIFFE-style certificates or JWTs. *Cost:* an issuer or CA to run; rotation and expiry outages; JWTs replay more easily than mTLS. *Alternative:* short-TTL secrets from a secret manager.

**mTLS** authenticates and encrypts but does not authorize. Add per-method service policy and pass end-user context verifiably to avoid confused deputies. *Cost:* certificate operations, usually via a mesh or library.

**Zero trust (NIST SP 800-207).** Authenticate, authorize and log every request regardless of network origin; a policy decision point judges identity and asset state, enforcement points apply it. Use phishing-resistant MFA, device posture, microsegmentation. *Cost:* latency, effort, a policy plane that must stay up. *Alternative:* perimeter VPN, where one foothold reaches everything.

**Deployment baseline:** private data subnets, single ingress, filtered egress, separate environment accounts, no wildcard roles, just-in-time human access, policy-as-code, drift detection, non-root containers, no unmasked production data in staging. *Cost:* access friction.

## Encryption and key management

**Envelope encryption.** A KMS/HSM key-encryption key wraps data keys, stored beside the data they encrypt. Bind tenant and record IDs as authenticated context so ciphertext cannot be swapped.

- **Cost / failure:** KMS latency, quota and outage; cached data keys widen exposure; lost key means lost data; encrypted fields resist search.
- **Rotation:** rotating the wrapping key does not re-encrypt data, rotate data keys or repair a leaked one.
- **Alternative:** disk encryption alone if only media theft matters.

| Layer | Stops | Does not stop |
|---|---|---|
| Disk encryption | Stolen media | Compromised app or database |
| Field encryption | Dumps, DBA reads | Compromised service that can decrypt |
| TLS 1.3, internal mTLS | Network interception | Malicious endpoint |
| Confidential computing | Operator access to data in use | Bugs in trusted code |
| End-to-end encryption | A server reading content | Compromised clients, metadata |

- **Confidential computing** (e.g. Apple Private Cloud Compute): costs attestation complexity and hard debugging.
- **HSMs** for root, CA, signing and payment keys: costly, throughput-limited, ceremony.
- **Customer-held keys:** their key outage becomes yours.
- **Secrets:** secret manager, dynamic credentials, none in code or images, scanning, compromise runbook. The manager is tier-0.

**End-to-end encryption.** The server relays ciphertext. Signal is the reference: authenticated key agreement plus a ratchet for forward secrecy and post-compromise recovery, with post-quantum components. The key directory is the trust anchor (safety numbers or key transparency); backups and multi-device sync are the usual holes. *Cost:* no server search or spam scanning; metadata still leaks; abuse reports need client disclosure. *Alternative:* encryption in transit and at rest with audited access.

## Post-quantum readiness

Recorded traffic may be decrypted later ("harvest now, decrypt later"); Cloudflare advises prioritizing data needing 3-10 years of secrecy. Standards: ML-KEM (FIPS 203) for key establishment; ML-DSA and SLH-DSA (FIPS 204, 205) for signatures. NIST dates are in the last table.

1. Enable hybrid X25519MLKEM768 in TLS 1.3 for long-secret data, including internal and CDN-to-origin links.
2. Crypto agility: algorithm and key IDs with versions, no hard-coded sizes, downgrade protection.
3. Keep a cryptographic inventory (CBOM).
4. Plan signature migration (CA, token signing, firmware); ask HSM vendors for timelines.

- **Cost / failure:** larger handshakes; one classical hop undoes protection; hybrids need careful analysis. Signatures lag on size and certificate support.
- **Alternative:** defer for short-lived data, but keep agility.

Automate certificate issuance and deployment: public TLS lifetimes are shrinking.

## Tenant isolation and residency

| Model | Isolation | Cost |
|---|---|---|
| Database or cell per tenant | Strongest | Price, fleet migrations |
| Schema per tenant | Medium | Migration fan-out |
| Shared tables + row-level security (RLS) | Weakest default | One missed filter is a breach |
| Hybrid by tier | Mixed | Two paths to run |

- Tenant ID comes from verified identity, never a client header; re-check in async consumers.
- Postgres: force RLS, non-superuser role without `BYPASSRLS`, set context per transaction (pools leak state), fail closed.
- Put tenant in cache keys, object paths and search filters; return 404 across tenants.
- Limit requests, queues and connections per tenant; test cross-tenant access automatically.

**Residency.** Regional cells with pinned keys and backups, plus a thin global control plane without personal data. Check logs, analytics, support tools and subprocessors. *Cost:* duplicated stacks, harder global queries and uniqueness, painful tenant moves. *Alternative:* one region plus a lawful transfer mechanism if nothing requires locality; such mechanisms face court challenges, so keep region a routing attribute.

## Privacy by design

**Minimize.** Collect for a purpose, set TTLs, keep PII out of logs and URLs. A **PII vault** gives services tokens instead of values. *Cost:* a critical, high-value dependency; harder joins. *Alternative:* field encryption in place.

**Erasure.** GDPR Article 17 requires erasure without undue delay on listed grounds, with exceptions such as legal obligation and claims.

- Live stores, caches, indexes, ML datasets, processors: a data map plus an orchestrator tracking completion.
- Immutable logs: pseudonymous IDs with a deletable identity map, or a per-subject key you destroy (crypto-shredding).
- Backups: defined retention plus a deletion ledger replayed after restore. The EDPB's February 2026 report accepts that editing backups is not always advisable, but expects erasures to be re-applied.
- **Cost / failure:** per-subject key volume; plaintext derived copies survive shredding; mapped pseudonyms remain linkable. No regulator endorsement of crypto-shredding was found, so do not promise it suffices.

**Compliance scoping.** Name the regimes, shrink what they touch, confirm with counsel or an assessor.

| Regime | Design consequence |
|---|---|
| GDPR | Retention, erasure, access, transfer controls |
| PCI DSS (4.0.1, as of Dec 2026) | Hosted fields or redirects keep card numbers off your servers; segment the rest. Token systems and iframe pages may stay in scope (unverified) |
| SOC 2 | Access reviews, change control, evidence; Type 2 tests operation over time (unverified) |
| HIPAA | Business associate agreements, encryption, MFA, access audit |
| EU Cyber Resilience Act | Vulnerability reporting and secure development for digital products |

## Money-movement correctness

| Technique | Do | Cost / failure |
|---|---|---|
| Idempotency key | Client key per write, inserted in the same transaction; replay result; reject changed parameters; handle in-flight duplicates | Storage; retry after expiry reruns |
| Outbox | Commit event with state, publish later | Lag; consumers deduplicate |
| Double-entry ledger | Append-only; reversing entries; derived balances; integer minor units | Growth; snapshots; hot-account contention |
| Clearing accounts | Money in flight nets to zero; residue exposes bugs | Needs alert owner |
| Reconciliation | Match processor and bank records continuously | After-the-fact; needs repair flow |
| Webhooks | Verify signatures; expect duplicates, reordering | Also poll for misses |

Recompute amounts server-side; step-up auth for payout changes; dual control for manual adjustments. A processor can hold card data and funds flow, but you still need idempotency and reconciliation.

## Abuse, DDoS and rate limiting

Large network attacks often end within minutes, so mitigation must be automatic.

| Control | Cost / failure |
|---|---|
| L3/4: anycast edge or scrubbing; origin accepts only edge traffic | Vendor dependency; leaked origin address bypasses it |
| DNS: resilient anycast provider | Provider outage |
| L7: caching, rate limits, bot challenges, query-cost limits | False positives, user friction |
| WAF: virtual patching | Blind to business logic and object authorization |

**Limiters (Stripe's set):** per-user token bucket, concurrency limiter, load shedder reserving capacity for critical calls, worker-utilization shedder. Return 429 with `Retry-After`; choose fail-open or fail-closed per endpoint. *Cost:* shared counters add latency and a dependency; local ones are inexact.

**Bots and fraud:** behavior and device signals, per-account velocity limits, breached-password checks, risk scoring with a safe default, review queues. *Failure:* IP-only limits punish shared NATs and miss distributed attackers.

## API and web risks

Review against the OWASP API Top 10 and web Top 10:

- **Broken object, property or function authorization:** check at the data layer; explicit schemas.
- **Authentication:** standard protocols; throttle login and recovery.
- **Resource consumption and business-flow abuse:** pagination caps, cost budgets, timeouts, per-flow velocity limits.
- **SSRF:** egress allowlist; block internal and metadata addresses.
- **Injection:** parameterized queries, output encoding.
- **Misconfiguration and inventory:** infrastructure as code; retire old versions.
- **Third-party APIs and errors:** validate responses; fail closed.

*Cost:* strict schemas and caps can break clients. A gateway can handle authentication and limits; object checks stay in the service.

## Supply chain

Dependencies and CI are attack surface; npm worms such as 2025's Shai-Hulud spread through them.

| Control | Cost / limit |
|---|---|
| Lockfiles, pinning, CI actions pinned by digest | Slower patching; automate update PRs |
| Restrict install scripts | Exceptions needed |
| Ephemeral CI, OIDC federation | Pipeline rework |
| Phishing-resistant MFA for maintainers | Enrollment, recovery |
| SLSA build provenance | Says nothing about code quality or malicious producers |
| Sign artifacts (e.g. Sigstore), verify at deploy | Useless unless enforced |
| SBOM, to answer "are we affected?" | Stale unless built per release |

After a compromise, rotate every credential the build could read.

## Audit and security failure modes

Keep audit events (actor, action, resource, authority, outcome) apart from operational logs, in a separate append-only or WORM account. Alert on privilege grants and unusual key use. Log IDs, not payloads. *Cost:* storage and alert fatigue.

Decide failure behavior in advance:

- **Identity provider down:** existing sessions continue, new logins fail.
- **Authorization down:** fail closed for writes and sensitive reads.
- **KMS down:** how long may cached data keys serve?
- **Certificate or signing key expiry:** auto-renew, alert, overlap keys.

## LLM and agent security

A model cannot reliably separate instructions from data, so any page, email or tool output may steer it. Prompt injection heads the OWASP LLM Top 10 (2025 and 2026 editions). Constrain authority architecturally.

| Rule | Cost / limit |
|---|---|
| Lethal trifecta: private data + untrusted content + external communication enables exfiltration (unverified) | Removing one cuts features |
| Rule of Two: at most two of untrusted input, sensitive access, state change or external communication per session, else human approval (unverified) | No guarantee; approval fatigue |
| Filters are one layer, not a boundary; adaptive attacks beat them (unverified) | Added latency |
| Planner never reads untrusted text; quarantined parser has no tools; track provenance (CaMeL, unverified) | Less utility; policy writing |
| Tools are authorization: narrow scopes, short-lived user-delegated tokens, approval for irreversible actions, egress allowlist, sandbox, call logs | Plumbing, latency |
| RAG: apply the user's ACL at retrieval | Permission sync into index |
| Treat output as untrusted; block auto-loading links and images | Plainer rendering |
| Cap tokens, steps and spend | Tasks may stop early |

- **Agents:** least agency (no more autonomy than the task justifies). Also model goal hijack, tool misuse, memory poisoning, agent-to-agent messaging and cascading failures.
- **MCP over HTTP with authorization:** the server is an OAuth resource server; clients send `resource`; servers validate audience and never pass tokens through.
- **Alternative:** a fixed workflow where the model fills typed fields and code decides actions.

## Security section every design answer should include

1. **Assets and data classes:** credentials, PII, payments, secrets.
2. **Actors and trust boundaries,** on the diagram.
3. **Top 3-5 threats,** each with a control.
4. **Authentication:** users, services, recovery, step-up.
5. **Authorization:** model, enforcement point, tenancy, revocation.
6. **Data protection:** TLS, envelope encryption, secrets, rotation, agility.
7. **Privacy and compliance:** retention, erasure, residency, regimes.
8. **Abuse and availability:** edge, limits, shedding, idempotency.
9. **Supply chain and deployment:** network, IAM, signed artifacts, SBOM.
10. **Audit and detection:** events, alerts, incident path.
11. **AI, if present:** Rule of Two, tool scopes, approvals, retrieval ACLs.
12. **Residual risks and trade-offs.**

## Interview one-liners

- "Passkeys for people, workload identity for services, checks on every object."
- "RBAC for roles, ReBAC for sharing, consistency tokens for revocation."
- "Idempotency at the edge, double entry in the middle, reconciliation at the back."
- "Hidden origin behind anycast; limit by identity; shed by priority."
- "Hybrid key exchange now, signatures next, agility always."
- "No agent session gets untrusted input, private data and external actions together."

## Volatile facts (verify before quoting)

| Fact | As of | Source URL |
|---|---|---|
| OAuth 2.1 is still an Internet-Draft (rev -17, 31 Oct 2026) | Dec 2026 | https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/ |
| IR 8547 final: deprecate after 2030, disallow after 2035 | Oct 2026 | https://csrc.nist.gov/pubs/ir/8547/final |
| US high-value and high-impact federal systems: PQ key establishment by end-2030, signatures by end-2031 (EO 14412, OMB M-26-15) | Jun 2026 | https://labs.cloudsecurityalliance.org/research/csa-research-note-nist-ir8547-pqc-transition-20261030-csa-st/ |
| Hybrid PQ TLS: about 70% of browser traffic to Cloudflare, about 15% of origins | Sep 2026 | https://blog.cloudflare.com/post-quantum-visibility/ |
| Public TLS maximum validity 200 days; 100 from 15 Mar 2027; 47 from 15 Mar 2029 (unverified) | Dec 2026 | https://www.digicert.com/faq/tls-ssl-certificate-validity |
| EU-US Data Privacy Framework upheld Sep 2025; appeal pending (unverified) | Dec 2025 | https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law-blog/20251201-european-court-of-justice-to-review-challenge-to-eu-us-data-privacy-framework |
| HIPAA Security Rule changes (proposed Jan 2025) not final; projected July 2027 (unverified) | Jul 2026 | https://hklaw.com/en/insights/publications/2026/07/hipaa-security-rule-amendments-now-projected-for-july-2027 |
| EU CRA: reporting applies from 11 Sep 2026, main duties from 11 Dec 2027 | Dec 2026 | https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act |
| Stripe replays the first result for an idempotency key; keys prunable after 24 hours (unverified) | Dec 2026 | https://docs.stripe.com/api/idempotent_requests |
| OWASP editions: web 2025, API 2023, LLM 2026 (Aug 2026; the list page still showed 2025 entries), Agentic 2026 | Dec 2026 | https://top10.owasp.org/2025/0x00_2025-Introduction https://api-security.owasp.org/editions/2023/en/0x11-t10 https://genai.owasp.org/llm-top-10/ https://genai.owasp.org/top-10-for-agentic-applications-2026/ |
| MCP authorization specification revision 2026-07-28 | Dec 2026 | https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization |

## Sources

- https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
- https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
- https://www.rfc-editor.org/rfc/rfc9700.html
- https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/
- https://raw.githubusercontent.com/GenAI-Security-Project/GenAI-LLM-Top10/main/README.md
- https://www.rfc-editor.org/rfc/rfc8725.html
- https://www.rfc-editor.org/rfc/rfc9449.html
- https://www.w3.org/TR/webauthn-3/
- https://www.cncf.io/announcements/2022/09/20/spiffe-and-spire-projects-graduate-from-cloud-native-computing-foundation-incubator
- https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/
- https://openfga.dev/docs/authorization-concepts
- https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-207.pdf
- https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/concepts.html
- https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html
- https://security.apple.com/blog/private-cloud-compute/
- https://signal.org/blog/spqr/
- https://csrc.nist.gov/pubs/fips/203/final
- https://csrc.nist.gov/pubs/ir/8547/final
- https://labs.cloudsecurityalliance.org/research/csa-research-note-nist-ir8547-pqc-transition-20261030-csa-st/
- https://blog.cloudflare.com/post-quantum-visibility/
- https://www.digicert.com/faq/tls-ssl-certificate-validity
- https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html
- https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law-blog/20251201-european-court-of-justice-to-review-challenge-to-eu-us-data-privacy-framework
- https://gdpr-info.eu/art-17-gdpr/
- https://www.edpb.europa.eu/system/files/2026-02/edpb_cef-report_2025_right-to-erasure_en.pdf
- https://cloudsecurityalliance.org/blog/2023/10/05/the-5-soc-2-trust-services-criteria-explained
- https://www.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf
- https://hklaw.com/en/insights/publications/2026/07/hipaa-security-rule-amendments-now-projected-for-july-2027
- https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act
- https://docs.stripe.com/api/idempotent_requests
- https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement
- https://stripe.com/blog/rate-limiters
- https://blog.cloudflare.com/ddos-threat-report-2026-h1/
- https://blog.cloudflare.com/no-scrubs-architecture-unmetered-mitigation/
- https://api-security.owasp.org/editions/2023/en/0x11-t10
- https://top10.owasp.org/2025/0x00_2025-Introduction
- https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem
- https://slsa.dev/spec/v1.2/about
- https://github.com/npm/provenance
- https://genai.owasp.org/llm-top-10/
- https://simonwillison.net/2025/jun/16/the-lethal-trifecta/
- https://simonwillison.net/2025/Nov/2/new-prompt-injection-papers/
- https://arxiv.org/abs/2503.18813
- https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- https://genai.owasp.org/top-10-for-agentic-applications-2026/
