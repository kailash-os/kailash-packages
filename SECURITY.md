# Security Policy

## Reporting a vulnerability

Report security bugs and vulnerabilities to
**[shain.singh@owasp.org](mailto:shain.singh@owasp.org)** — or use GitHub's private
vulnerability reporting: [Report a vulnerability](https://github.com/kailash-os/kailash-os/security/advisories/new).
Do not open a public issue for an unreported vulnerability.

Email reports may be encrypted to the OpenPGP keys below. Include a description of
the issue, steps to reproduce, and the affected version or commit. Reports are
triaged within a few days; accepted issues receive a fix and a release. Honour
responsible disclosure until an advisory is published.

## Scope

This repository is the packaging overlay of the
[Kailash OS](https://github.com/kailash-os/kailash-os) distribution. Its
security surface is **supply-chain integrity**, not runtime behaviour:

- **Manifest compromise** — a `manifest/tools.yaml` entry that resolves to
  something other than its record declares (name, upstream URL, licence,
  safety level), or a category entry that diverges from the ATLAS/OWASP
  binding it claims.
- **Source-pin drift** — `nvfetcher` pins whose fetched content does not
  match the recorded hash, or pins updated separately from the manifest
  entry they belong to.
- **Derivation tampering** — `pkgs/` derivations that alter, substitute or
  additionally enable anything beyond their pinned source (especially
  network access or executables not declared by the manifest).
- **Safety-level mislabeling** — an offensive tooling entry
  (`layer-attack`) whose declared safety level understates what the tool
  does; active-exploit tools must remain double-gated via the OS side.

Vulnerabilities in the OS runtime, the lab-mode gating or the CLI belong to
[kailash-os/kailash-os](https://github.com/kailash-os/kailash-os/security/advisories/new).

## Secret hygiene

- Secret scanning and push protection stay enabled in repo settings.
- `detect-private-key` runs on every change via the pre-commit hook set.
- Environment secrets (sops-nix) are read at runtime — never committed;
  never paste decrypted secrets in issues or PRs.

## How this repository maintains security hygiene

**Supply-chain and dependency integrity**

- Dependency Review — every PR is checked for license and vulnerability
  differences versus its base
  ([.github/workflows/dependency-review.yml](.github/workflows/dependency-review.yml)).
- OpenSSF Scorecard — run on every change; results publish as a badge and
  SARIF code-scanning upload.
- Flake inputs and nvfetcher pins are hash-locked; the manifest is reviewed
  as data — every tool entry, its licence and its safety level are
  declarative records, not hand-kept prose.

**Reproducibility controls**

- All commits are GPG/SSH-signed; unsigned commits are not merged.
- pre-commit hooks run the CI set locally before every commit/push.

**Known boundaries, stated plainly**

- The distribution is pre-release: CI gates prove build health and layout
  integrity, not production readiness. Scope exclusions (what Kailash
  deliberately does not ship) are documented in the project paper and PRD.

Open a [general issue](https://github.com/kailash-os/kailash-os/issues/new) for
non-sensitive questions; security reports follow the channels above.

## OpenPGP key

**Post-quantum certificate — preferred** (RFC 9980 v6: ML-DSA-65+Ed25519 signing · ML-KEM-768+X25519 encryption subkey).

- Fingerprint: `4782E4E6B734FCA0D5DA7EB134089DA2AA306113C755E8290C626905BA1E153E`
- Fetch, verify, then encrypt (the fingerprint comparison after download is
  mandatory: keyserver lookups by email are not authenticated, and
  keys.openpgp.org cannot serve v6 certificates by fingerprint URL at
  all — its by-fingerprint endpoint accepts 40-hex v4 fingerprints only):

  ```
  curl -fsSL https://keys.openpgp.org/vks/v1/by-email/shain.singh@owasp.org -o shain-singh-pq.asc
  sq inspect shain-singh-pq.asc   # fingerprint MUST match 4782E4E6… above
  sq encrypt --for-file shain-singh-pq.asc -o msg.pgp report.txt
  ```

  Do not send reports through clients that auto-fetch keys by email
  without fingerprint verification (e.g. Thunderbird's automatic mode).
  Current v6-9980-aware verifiers: Sequoia (`sq`) and RNP 0.19 prerelease
  (Thunderbird's post-quantum pilot). GnuPG cannot parse v6 certificates
  yet — use the classical key below there.

**Classical fallback** (RSA-4096, verifiable by GnuPG and all current OpenPGP tooling).

- Fingerprint: `9CB1781DC2BB28D37A0155DCAAF8226F3F4C1712`
- Fetch: <https://keys.openpgp.org/vks/v1/by-fingerprint/9CB1781DC2BB28D37A0155DCAAF8226F3F4C1712>

Both keys belong to the same maintainer; the classical key stays active while v6 support rolls out.
