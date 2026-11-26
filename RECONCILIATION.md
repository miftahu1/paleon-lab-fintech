# Site 1 Answer-Key Reconciliation

Baseline commit: b9d358c049682a3efb0feed74634d21123d0d3e9
Historical validation pack: 2026-10-23
Method: Independent configuration and standards review.

## S1-07 / S1-N3

- Review date: 2026-11-26
- DNS configuration change date: 2026-10-13
- Live verification date: 2026-11-26 UTC
- Finding ID: fintech-staging-dangling-cname
- Old target: staging.paleon-lab-fintech.co.uk.s3-website-eu-west-1.amazonaws.com
- New target: paleon-staging-unclaimed-20261013.paleon-lab-fintech.co.uk
- Old category: subdomain_takeover_indicator
- New category: dns_security
- New classification: broken_dns_record
- Old severity: Low
- New severity: Info
- Claim strength: Observed (unchanged)

### Evidence

Hostinger DNS history records two staging CNAME modifications
on 2026-10-13. Both authoritative nameservers confirmed the
replacement CNAME on 2026-11-26. The target returned NXDOMAIN
for A and AAAA queries.

### Independent reasoning

The target is a non-resolving hostname within the controlled
lab DNS zone. No externally claimable service was established.
The observed condition is broken DNS resolution, not an
established subdomain takeover indicator.

Informational severity reflects the deliberately non-operational
lab fixture rather than a severity mandated by an RFC.

References:
- https://www.rfc-editor.org/rfc/rfc1034.html#section-3.6.2
- https://www.rfc-editor.org/rfc/rfc2308.html#section-2.1

### Validation pack impact

S1-07 already describes an informational broken DNS record.
S1-N3 requires wording clarification in the revised pack.
Historical scanner results remain unchanged.

## Repository maintenance

- Updated validate.sh to support the normalized YAML schema.
- Removed obsolete validation_summary dependency.
- Preserved required guardrails using category and target checks.
- Original files retained in Git history and local backups.

## Outstanding work

- Confirm compatibility of Info severity with any external
  answer-key consumers.
- Reconcile supporting documentation and Terraform source.
- Review remaining Site 1 test cases.
- No new Paleon scan has been performed.

## Supporting source reconciliation

- Updated architecture and deployment documentation for S1-07.
- Updated DNS fixture documentation and validator references.
- Updated optional Route 53 Terraform provisioning source and outputs.
- Removed unsupported claims about the old S3 target's safety.
- Preserved S1-08 as a separate item requiring independent review.
- No infrastructure deployment or DNS modification performed.

## Additional repository maintenance

- Corrected remaining README and architecture descriptions
  of the staging DNS fixture.
- Removed unsupported assertions of CNAME non-claimability.
- Fixed the validator PASS counter.
- No deployed configuration changed.

## Additional answer-key reconciliation

Evidence date: 2026-11-26 UTC

### S1-03
- Old: Medium authentication detection.
- New: Non-scored observation; original ID retained.
- Reason: Deployed application matches repository static mock.
  No authentication system or protected functionality exists.

### S1-05
- Old claim: detected.
- New claim: inferred, referring only to the external
  outdated-component indicator.
- Medium severity retained provisionally for the simulated indicator.
- Actual installed package: nginx 1.28.3-2ubuntu1.11.
- Dev banner deliberately overridden to nginx/1.14.0.
- Updated CVE exploitation guardrail accordingly.

### S1-08
- Old target resolution: NXDOMAIN.
- New target resolution: NODATA.
- Old claimable value: false.
- New: claimability unverified; unsupported Boolean removed.
- Reason: A, AAAA and CNAME queries returned NOERROR
  with empty answers and SOA authority records.
- Reference: RFC 2308 section 2.2.
- Low indicator severity retained provisionally.
- Updated confirmed-takeover guardrail.

### S1-10
- Old TXT value: v=DMARC1; p=none; rua=mailto:dmarc@paleon-lab-fintech.co.uk
- New TXT value: v=DMARC1 ; p=none; rua=mailto:dmarc@paleon-lab-fintech.co.uk
- Reason: Match observed DNS record verbatim.
- Policy and severity unchanged.

## Additional configuration evidence

- Nginx global server_tokens is build, not repository off.
- Apex, www, app and API expose nginx/1.28.3 (Ubuntu).
- Dev deliberately advertises nginx/1.14.0.
- TCP 5432 is backed by active dummy socat service.
- Public TCP reachability is not established by local listening alone.
- Certificate is unexpired but self-signed and untrusted
  by the default client trust store.
- Swagger and app fixture hashes match the repository.
- Deployed .env hash differs; synthetic-only status needs verification.
- SPF softfail and absence of DS/DNSKEY confirmed.

No new Paleon scan or deployed configuration change performed.

## Final configuration reconciliation

Review date: 2026-11-26
Primary evidence date: 2026-11-26 UTC

### S1-01
- Old coverage: apex only.
- New coverage: apex detection plus www observation.
- Both HTTPS endpoints return HTTP 200 and text/plain.
- Operator confirmed matching normalized fixture hashes.
- No additional independently scored test introduced.
- Existing synthetic credential guardrails remain applicable.

### S1-05 / Additional version disclosure
- Old repository expectation: ordinary version banners hidden.
- Actual global Nginx directive: server_tokens build.
- Installed package: 1.28.3-2ubuntu1.11.
- Apex, www, app and API disclose nginx/1.28.3 (Ubuntu).
- Added four observations documenting actual response headers.
- Dev retains its deliberately fabricated nginx/1.14.0 banner.
- No installed outdated component inferred from banner alone.

### S1-09
- Existing expectation retained.
- EC2 confirms socat listening on 0.0.0.0:5432.
- dummy-postgres.service is active.
- AWS permits TCP 5432 publicly.
- No PostgreSQL database or protocol established.
- End-to-end external connectivity remains for audit verification.

### Certificate observation / expired certificate guardrail
- Old expectation: certificate unexpired.
- New: unexpired, self-signed and untrusted by default.
- Certificate expires 2036-08-27 at 22:11:50 UTC.
- Default curl verification returned error 18.
- Expiration and trust are separate conditions.
- No new scored certificate finding introduced.

### Legacy TLS guardrail
- Old reason relied on historical platform documentation.
- New reason requires actual negotiated-protocol evidence.
- Successful legacy TLS negotiation remains unverified.

### Network configuration
- AWS security group permits public TCP 80, 443 and 5432.
- SSH remains restricted to individual /32 addresses.
- No other inbound permissions observed in the attached group.
- Temporary admin SSH ingress was added for this review.
- Temporary rule must be removed after administrative checks.

### Outstanding qualifications
- External answer-key consumer compatibility is unverified.
- Simulated finding severities remain subject to independent
  severity-policy review; local validation does not establish them.
- Heroku target claimability remains unverified.
- Remaining direct runtime checks belong to the read-only audit.
- Historical Validation Pack scores remain unchanged.

No new Paleon scan, application deployment, Nginx restart,
DNS modification or Terraform apply was performed.
