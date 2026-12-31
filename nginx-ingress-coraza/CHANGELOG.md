# Changelog

All notable changes to the `nginx-ingress-coraza` image are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Image versions follow the pinned NGINX Ingress Controller (NIC) version instead of Semantic Versioning; a `-N` suffix marks a component-only rebuild on the same NIC version (see [README — update procedure](README.md#keeping-components-up-to-date)).

When publishing a new version, add a row to the component version matrix **and** a release section below.

## Withdrawn versions

> [!WARNING]
> The version tags `5.4.1`, `5.4.2`, `5.4.3`, `5.5.0`, `5.5.1`, `5.5.1-2`, `5.5.1-pr54-websocket` and `5.5.3` (and their `sha-*` twins) were **withdrawn on 2026-09-02** and can no longer be pulled. A faulty registry cleanup job had deleted the untagged child manifests (per-arch images, provenance) of these multi-arch images; the loss was discovered after GitHub's 30-day restore window had expired, so the broken tags were removed rather than left dangling. They were **not** rebuilt: a rebuild would produce different digests without the original SLSA provenance and would no longer satisfy the published verification policy — for what are, by now, outdated NIC versions.
>
> **Upgrade to `5.5.4` or later.** If you have a hard requirement on an older NIC version, open an issue — it can be re-released through CI as a new revision tag (e.g. `5.5.1-3`) with a complete signature and provenance chain.

## Component version matrix

| Image version | Published  | NIC     | coraza-nginx | libcoraza        | OWASP CRS | Go (builder) | Alpine (CRS stage) |
| ------------- | ---------- | ------- | ------------ | ---------------- | --------- | ------------ | ------------------ |
| `5.8.2`       | 2026-12-31 | `5.8.2` | `v0.23.0`    | `v1.9.0`         | `v4.32.0` | `1.27`       | `3.25`             |
| `5.8.0`       | 2026-11-19 | `5.8.0` | `v0.23.0`    | `v1.8.1`         | `v4.30.0` | `1.27`       | `3.24`             |
| `5.7.1`       | 2026-11-06 | `5.7.1` | `v0.23.0`    | `main@3ab0726` ‡ | `v4.30.0` | `1.27`       | `3.24`             |
| `5.7.0`       | 2026-10-21 | `5.7.0` | `v0.23.0`    | `v1.8.0`         | `v4.30.0` | `1.27`       | `3.24`             |
| `5.6.3`       | 2026-10-01 | `5.6.3` | `v0.21.0`    | `v1.8.0`         | `v4.29.0` | `1.27`       | `3.24`             |
| `5.6.1`       | 2026-09-07 | `5.6.1` | `v0.21.0`    | `v1.7.0`         | `v4.29.0` | `1.27`       | `3.24`             |
| `5.6.0`       | 2026-09-03 | `5.6.0` | `v0.21.0`    | `v1.7.0`         | `v4.29.0` | `1.27`       | `3.24`             |
| `5.5.4-2`     | 2026-08-31 | `5.5.4` | `v0.21.0`    | `v1.7.0`         | `v4.29.0` | `1.26`       | `3.24`             |
| `5.5.4`       | 2026-07-28 | `5.5.4` | `v0.20.0`    | `v1.6.0`         | `v4.28.0` | `1.26`       | `3.24`             |
| `5.5.3` †     | 2026-07-16 | `5.5.3` | `v0.11.4`    | `v1.6.0`         | `v4.28.0` | `1.26`       | `3.24`             |
| `5.5.1-2` †   | 2026-06-29 | `5.5.1` | `v0.11.4`    | `v1.6.0`         | `v4.27.0` | `1.26`       | `3.24`             |
| `5.5.1` †     | 2026-06-23 | `5.5.1` | `v0.11.2`    | `v1.6.0`         | `v4.27.0` | `1.26`       | `3.24`             |
| `5.5.0` †     | 2026-05-29 | `5.5.0` | `v0.11.0`    | `v1.6.0`         | `v4.26.0` | `1.26`       | `3.23`             |

† Withdrawn 2026-09-02 — no longer pullable, see [Withdrawn versions](#withdrawn-versions).

‡ Unreleased libcoraza `main` commit (version string `1.8.0`, Coraza `v3.8.1`), pinned until a libcoraza release shipped Coraza `>= v3.8.1` — see [5.7.1](#571---2026-11-06). Replaced by `v1.8.1` in [5.8.0](#580---2026-11-19).

Older releases (`5.4.3` and earlier) predate this changelog — see the git history of [Dockerfile](Dockerfile) and [VERSION](VERSION).

For details on upstream changes, always check the linked release notes.

## [Unreleased]

## [5.8.2] - 2026-12-31

### Security

- Coraza engine `v3.8.1` → `v3.9.0` (through libcoraza `v1.9.0`), two security releases. All earlier images are affected:
  - [v3.8.2](https://github.com/corazawaf/coraza/releases/tag/v3.8.2): 99 advisories (4 high, 94 medium, 1 low). The high ones: [GHSA-h6jr-ffqg-x3gx](https://github.com/corazawaf/coraza/security/advisories/GHSA-h6jr-ffqg-x3gx) (JSON body processor copies key paths with quadratic cost), [GHSA-9833-hx75-8r3x](https://github.com/corazawaf/coraza/security/advisories/GHSA-9833-hx75-8r3x) (quadratic CPU on multipart part names), [GHSA-269p-8pf3-v476](https://github.com/corazawaf/coraza/security/advisories/GHSA-269p-8pf3-v476) (memory blow-up from long variable keys) and [GHSA-w2wg-wch9-gm79](https://github.com/corazawaf/coraza/security/advisories/GHSA-w2wg-wch9-gm79) (`setenv` with a request value leaks C-heap memory on every match). Most medium ones are inspection bypasses in the multipart, XML and urlencoded body processors, in transformations and in operators
  - [v3.9.0](https://github.com/corazawaf/coraza/releases/tag/v3.9.0): 18 advisories (1 high, 17 medium), including [GHSA-3v33-7v5w-rmcf](https://github.com/corazawaf/coraza/security/advisories/GHSA-3v33-7v5w-rmcf) (high: XML request-body parsing can exhaust memory and crash Coraza). The shipped `coraza.conf` enables the XML body processor, so this applies out of the box
- OWASP CRS `v4.32.0`: 10 advisories. Two are detection bypasses: [GHSA-pp34-c549-grgj](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-pp34-c549-grgj) (PHP/JSP upload filenames ending in a backslash or `::$DATA`) and [GHSA-xgw6-x86j-693f](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-xgw6-x86j-693f) (a later argument could hide an earlier SQL tautology). The other eight make regexes in the 932, 933, 934, 941 and 942 rules cheaper so padded input cannot exceed the PCRE match limit or take quadratic time

### Changed

- NIC `5.8.0` → `5.8.2` (NGINX OSS 1.31.9 → 1.31.11) — release notes: [v5.8.1](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.8.1), [v5.8.2](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.8.2) (maintenance releases: NGINX OSS updates, dependency updates, CI rework)
- libcoraza `v1.8.1` → `v1.9.0` — release notes: [v1.8.2](https://github.com/corazawaf/libcoraza/releases/tag/v1.8.2) (Coraza `v3.8.2`), [v1.9.0](https://github.com/corazawaf/libcoraza/releases/tag/v1.9.0) (Coraza `v3.9.0`). Only the embedded engine changes. coraza-nginx's test suite passes unchanged against it ([coraza-nginx#179](https://github.com/corazawaf/coraza-nginx/pull/179))
- OWASP CRS `v4.30.0` → `v4.32.0` — release notes: [v4.31.0](https://github.com/coreruleset/coreruleset/releases/tag/v4.31.0), [v4.32.0](https://github.com/coreruleset/coreruleset/releases/tag/v4.32.0)
- Alpine (CRS download stage only) `3.24` → `3.25`
- refreshed drifted `golang:1.27-bookworm` builder digest (Go 1.27.4 → 1.27.5)
- coraza-nginx `v0.23.0` unchanged (already latest)
- default `coraza.conf` (and the example ConfigMap) synced with the [Coraza `v3.9.0` recommended config](https://github.com/corazawaf/coraza/blob/v3.9.0/coraza.conf-recommended). Response body inspection stays off, and the audit log still goes to stdout as JSON:
  - new limits: `SecArgumentsLimit 1000` (per source) and `SecUploadFileLimit 100` (multipart file parts), plus `SecResponseBodyJsonDepthLimit 1024`
  - new deny rules (status 400): 200013 (several `Content-Type` headers), 200009 (unparsable URI), 200004/200005 (argument limit reached in query/path or body; without them, filler parameters push a payload past the limit, out of sight of every `ARGS` rule), 200010 (request charset outside `utf-8`, `us-ascii`, `iso-8859-1`, `iso-8859-15`, `windows-1252`), 200011 (charset declared twice), 200007 (multipart `filename*` charset outside `utf-8`, `iso-8859-1`, `us-ascii`) and 200016 (`filename=` hidden in a quoted part name, which some backends read as an upload). 200012 (status 500) applies only to parsed JSON responses, so it stays inert while response body inspection is off
  - body-processor rules 200000/200001/200006 skip leading non-letters in `Content-Type`, and 200006 accepts any token before `+json`
  - rule 200003 logs which multipart check failed

### Upgrade notes

Review custom rules and exclusions before switching to blocking. In `DetectionOnly` (the shipped default) the changes below only alter what is logged:

- **New `coraza.conf` deny rules:** with `SecRuleEngine On`, requests with more than 1000 query, path or body arguments, more than 100 uploaded files, or a body charset outside the allow-list now get a 400. Check the audit log for rule ids 200004, 200005, 200003 and 200010 while still in `DetectionOnly`. Raise the limits or edit the allow-list in your `coraza-config` ConfigMap rather than removing the rules. Deployments that mount their own `coraza.conf`, such as an earlier copy of the example ConfigMap, keep the old rules until they copy the new ones over

- **CRS `v4.31.0` breaking change:** if you set `tx.allowed_methods` (900200) or `tx.allowed_http_versions` (900230) in your own config, wrap each entry in pipes, e.g. `|GET| |HEAD| |POST| |OPTIONS|`. With the old space-separated format, rules 911100 and 920430 flag every request. The shipped `crs-setup.conf` and `coraza.conf` do not set them
- **Coraza `v3.9.0`:** `REQUEST_URI` is now percent-decoded once (rules matching encoded text should move to `REQUEST_URI_RAW`), and `@rx` `^`/`$` anchor the whole value unless the pattern sets `(?m)`
- **Coraza `v3.8.2`/`v3.9.0`:** more malformed or ambiguous multipart and XML bodies set `MULTIPART_STRICT_ERROR` or `REQBODY_ERROR`, which the shipped rules 200002/200003 answer with 400. Request header values are trimmed, `TX:0`–`TX:10` exist only after a capture, and `RULE:severity` holds the number instead of the name. See the "Behaviour changes" sections of both release notes
- **Audit log status:** since libcoraza `1.8.2`, the audit record carries the status the rule asked for (200 for a `deny,status:200`, 403 for a bare `drop`), not the one sent on the wire. The nginx error log still reports the wire status ([coraza-nginx README](https://github.com/corazawaf/coraza-nginx#readme))

## [5.8.0] - 2026-11-19

### Changed

- NIC `5.7.1` → `5.8.0` (NGINX OSS 1.31.8 → 1.31.9) — release notes: [v5.8.0](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.8.0) (feature release: `connectionLimit` policy for VirtualServer, VirtualServerRoute and Ingress, JWT claim validation in the JWTAuth policy, variables in the `proxy-set-headers` annotation, auth response headers, self-contained Helm values schema for offline installs, selectable ExternalDNS CRD API version; plus a security-hardening sync and Go toolchain 1.27.4)
- libcoraza `main@3ab0726` → `v1.8.1` — release notes: [v1.8.1](https://github.com/corazawaf/libcoraza/releases/tag/v1.8.1). Ends the temporary `main` pin from [5.7.1](#571---2026-11-06): the first release to ship Coraza `v3.8.1`. Four commits ahead of the pinned one (`golang.org/x/sync` update and release chores), so the WAF engine is unchanged
- coraza-nginx `v0.23.0` and OWASP CRS `v4.30.0` unchanged (already latest)
- refreshed drifted base-image digests: `golang:1.27-bookworm` (Go 1.27.3 → 1.27.4) and `alpine:3.24` (Alpine 3.24.4, unchanged; base rebuild)

## [5.7.1] - 2026-11-06

### Security

- Coraza engine `v3.7.0` → `v3.8.1`, fixing the twelve [Coraza advisories](https://github.com/corazawaf/coraza/security/advisories) published 2026-10-02. All earlier images embed `v3.7.0` or older and are affected; the shipped `coraza.conf` enables request body access and the JSON body processor, so the body-processor issues apply out of the box. Notable:
  - [GHSA-6gcq-wc29-5xf2](https://github.com/corazawaf/coraza/security/advisories/GHSA-6gcq-wc29-5xf2) (high): a deeply nested JSON request body overflows the stack and crashes the NGINX worker. Triggers in `DetectionOnly` too, because the body is parsed either way
  - [GHSA-6r3q-mjv7-xr8m](https://github.com/corazawaf/coraza/security/advisories/GHSA-6r3q-mjv7-xr8m) (high): arguments beyond `ArgumentLimit` were dropped silently, so parameter flooding bypassed `ARGS`-targeted rules
  - inspection bypasses: [GHSA-5gj4-9gm7-2fx2](https://github.com/corazawaf/coraza/security/advisories/GHSA-5gj4-9gm7-2fx2) (JSON key collision), [GHSA-w253-m66g-rx24](https://github.com/corazawaf/coraza/security/advisories/GHSA-w253-m66g-rx24) (URL-encoded form `Content-Type` parameters), [GHSA-3wr7-993q-jrff](https://github.com/corazawaf/coraza/security/advisories/GHSA-3wr7-993q-jrff) (multipart `filename*`), [GHSA-g4qm-m288-5cp9](https://github.com/corazawaf/coraza/security/advisories/GHSA-g4qm-m288-5cp9) (cookie parser), [GHSA-pc5q-qfxp-ggqv](https://github.com/corazawaf/coraza/security/advisories/GHSA-pc5q-qfxp-ggqv) (`jsDecode`), [GHSA-r3rm-qphw-hh76](https://github.com/corazawaf/coraza/security/advisories/GHSA-r3rm-qphw-hh76) (truncated multipart vs. `MULTIPART_STRICT_ERROR`), [GHSA-x26q-wvhg-fh4m](https://github.com/corazawaf/coraza/security/advisories/GHSA-x26q-wvhg-fh4m) (`ProcessURI` parse failure)
  - resource exhaustion and log forgery: [GHSA-3c6w-j9xm-8h2h](https://github.com/corazawaf/coraza/security/advisories/GHSA-3c6w-j9xm-8h2h) (JSON response body recursion), [GHSA-rp9v-7xv3-r6g3](https://github.com/corazawaf/coraza/security/advisories/GHSA-rp9v-7xv3-r6g3) (multipart file handles), [GHSA-prpw-wwv7-xjjr](https://github.com/corazawaf/coraza/security/advisories/GHSA-prpw-wwv7-xjjr) (CRLF in native audit-log format)

### Changed

- NIC `5.7.0` → `5.7.1` (NGINX OSS 1.31.7 → 1.31.8) — release notes: [v5.7.1](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.7.1) (maintenance release: NGINX OSS 1.31.8, Go toolchain 1.27.3, dependency updates)
- libcoraza `v1.8.0` → `main@3ab0726` ([commit](https://github.com/corazawaf/libcoraza/commit/3ab07264b48fb52f3dc32997f9ae4a3d332cd7a5), 2026-11-01). **Temporary pin:** the latest release `v1.8.0` still embeds Coraza `v3.7.0`; `main` picked up Coraza `v3.8.1` in [#133](https://github.com/corazawaf/libcoraza/pull/133) and also carries `golang.org/x/net` security updates ([#135](https://github.com/corazawaf/libcoraza/pull/135), [#136](https://github.com/corazawaf/libcoraza/pull/136)). The library still reports version `1.8.0`, so coraza-nginx's `>= 1.8.0` gate passes. Return to a release tag as soon as one ships Coraza `>= v3.8.1`
- coraza-nginx `v0.23.0` and OWASP CRS `v4.30.0` unchanged (already latest)
- refreshed drifted base-image digests: `golang:1.27-bookworm` (Go 1.27.3, unchanged; base rebuild) and `alpine:3.24` (Alpine 3.24.4)

## [5.7.0] - 2026-10-21

### Changed

- NIC `5.6.3` → `5.7.0` (NGINX OSS 1.31.6 → 1.31.7) — release notes: [v5.7.0](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.7.0) (feature release: `least_time` load balancing on OSS, HTTP/2 upstream proxying and per-server HTTP/2 toggle, `use-forwarded-headers` ConfigMap key, opaque Secret support, `-latency-metrics-buckets` flag, topology-aware traffic distribution, cert-manager HTTP-01 challenges pass through TLS redirect and auth; plus a security-hardening sync)
- coraza-nginx `v0.21.0` → `v0.23.0` — release notes: [v0.22.0](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.22.0) (request body submitted to Coraza exactly once, phase 4 finalised before headers when the body is not inspected, bounded file-backed response inspection, WAF instances deduplicated by rule content, `SecRemoteRules` and rule-less `coraza on` now rejected at `nginx -t`), [v0.23.0](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.23.0) (transaction bound to the final location after rewrites, **every disruptive intervention now blocks — including bare `drop` and `deny,status:200`**, response headers inspected after the gzip/range filters, phase 4 finalised for bodyless 204/304 responses, policy redirects replace an existing `Location` header). Requires libcoraza >= 1.8.0, gated at build and runtime — already pinned
- OWASP CRS `v4.29.0` → `v4.30.0` — release notes: [v4.30.0](https://github.com/coreruleset/coreruleset/releases/tag/v4.30.0). Three security advisories: [GHSA-575j-qr6p-9763](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-575j-qr6p-9763) (932 RCE rules now inspect `REQUEST_FILENAME`, closing a path-based command-injection bypass), [GHSA-89h9-2j8h-9gp2](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-89h9-2j8h-9gp2) (mixed-case `CHARSET=` could skip the allow-list, 920480), [GHSA-qmx4-jfcv-fgww](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-qmx4-jfcv-fgww) (a second `_charset_` value could shadow a disallowed charset, 922100). Also fixes the broken "skip checking responses" feature, allows `application/*+json` and AWS JSON content types by default, adds `.claude` to restricted files
- libcoraza `v1.8.0` unchanged (already latest)
- refreshed drifted `golang:1.27-bookworm` builder digest (Go 1.27.1 → 1.27.3); `alpine:3.24` digest unchanged

## [5.6.3] - 2026-10-01

### Changed

- NIC `5.6.1` → `5.6.3` (NGINX OSS 1.31.4 → 1.31.6) — release notes: [v5.6.2](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.6.2) (bugfix: `updateAllConfigsOnBatch` is reset after batch mode ends; NGINX OSS update), [v5.6.3](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.6.3) (NGINX OSS 1.31.6)
- libcoraza `v1.7.0` → `v1.8.0` — release notes: [v1.8.0](https://github.com/corazawaf/libcoraza/releases/tag/v1.8.0) (exports `coraza_is_response_body_accessible` to C consumers). coraza-nginx `v0.21.0` gates on libcoraza >= 1.7 at build and runtime, so 1.8 is accepted without a module change
- coraza-nginx `v0.21.0` and OWASP CRS `v4.29.0` unchanged (already latest)
- refreshed drifted base-image digests: `golang:1.27-bookworm` (Go 1.27.1) and `alpine:3.24` (Alpine 3.24.2)

## [5.6.1] - 2026-09-07

### Changed

- NIC `5.6.0` → `5.6.1` (NGINX OSS 1.31.4, unchanged) — release notes: [v5.6.1](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.6.1) (bugfix release: path quoting on v1 Ingress)
- all other components unchanged (already latest): coraza-nginx `v0.21.0`, libcoraza `v1.7.0`, OWASP CRS `v4.29.0`, Go `1.27`, Alpine `3.24` — no base-image digest drift

## [5.6.0] - 2026-09-03

### Changed

- NIC `5.5.4` → `5.6.0` (NGINX OSS 1.31.4) — release notes: [v5.6.0](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.6.0). Upstream OSS images are now [built from scratch](https://github.com/nginx/kubernetes-ingress/pull/10159), shrinking this image by ~350 MB per platform (473 MB → 119 MB on amd64)
- Go builder `1.26` → `1.27` — [release notes](https://go.dev/doc/go1.27)
- coraza-nginx `v0.21.0`, libcoraza `v1.7.0` and OWASP CRS `v4.29.0` unchanged (already latest)

## [5.5.4-2] - 2026-08-31

### Changed

- coraza-nginx `v0.20.0` → `v0.21.0` — release notes: [v0.20.1](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.20.1) (audit record now written when an internal redirect hides the LOG-phase ctx), [v0.21.0](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.21.0) (requires libcoraza >= 1.7, gated at build and runtime)
- libcoraza `v1.6.0` → `v1.7.0` — release notes: [v1.7.0](https://github.com/corazawaf/libcoraza/releases/tag/v1.7.0) (exports `coraza_is_request_body_accessible` and the library version to C consumers)
- OWASP CRS `v4.28.0` → `v4.29.0` — release notes: [v4.29.0](https://github.com/coreruleset/coreruleset/releases/tag/v4.29.0)
- refreshed drifted base-image digests: `nginx/nginx-ingress:5.5.4` (upstream re-push) and `golang:1.26-bookworm` (Go 1.26.7)

## [5.5.4] - 2026-07-28

### Changed

- NIC `5.5.3` → `5.5.4` — release notes: [v5.5.4](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.5.4)
- coraza-nginx `v0.11.4` → `v0.20.0` — release notes: [v0.20.0](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.20.0)

## [5.5.3] - 2026-07-16

> **Withdrawn 2026-09-02** — no longer pullable, see [Withdrawn versions](#withdrawn-versions).

### Changed

- NIC `5.5.1` → `5.5.3` (NGINX OSS 1.31.3) — release notes: [v5.5.2](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.5.2), [v5.5.3](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.5.3)
- OWASP CRS `v4.27.0` → `v4.28.0` — release notes: [v4.28.0](https://github.com/coreruleset/coreruleset/releases/tag/v4.28.0)
- default `coraza.conf` (and the example ConfigMap) now follows the [Coraza recommended config](https://github.com/corazawaf/coraza/blob/main/coraza.conf-recommended): JSON/XML request-body processors, body-parse-failure rules, body-limit tuning
- refreshed drifted `golang:1.26-bookworm` builder digest (Go 1.26.5)

## [5.5.1-2] - 2026-06-29

> **Withdrawn 2026-09-02** — no longer pullable, see [Withdrawn versions](#withdrawn-versions).

### Changed

- coraza-nginx `v0.11.2` → `v0.11.4` — release notes: [v0.11.3](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.11.3), [v0.11.4](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.11.4)
- refreshed drifted `golang:1.26-bookworm` builder digest

## [5.5.1] - 2026-06-23

> **Withdrawn 2026-09-02** — no longer pullable, see [Withdrawn versions](#withdrawn-versions).

### Changed

- NIC `5.5.0` → `5.5.1` (NGINX OSS 1.31.2) — release notes: [v5.5.1](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.5.1)
- coraza-nginx `v0.11.0` → `v0.11.2` — release notes: [v0.11.1](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.11.1), [v0.11.2](https://github.com/corazawaf/coraza-nginx/releases/tag/v0.11.2)
- OWASP CRS `v4.26.0` → `v4.27.0` — release notes: [v4.27.0](https://github.com/coreruleset/coreruleset/releases/tag/v4.27.0)
- Alpine `3.23` → `3.24` (CRS downloader stage) — [release announcements](https://alpinelinux.org/releases/)

## [5.5.0] - 2026-05-29

> **Withdrawn 2026-09-02** — no longer pullable, see [Withdrawn versions](#withdrawn-versions).

### Changed

- NIC `5.4.3` → `5.5.0` — release notes: [v5.5.0](https://github.com/nginx/kubernetes-ingress/releases/tag/v5.5.0)

<!-- Older versions have no nginx-ingress-coraza-<version> git tag (tagging was introduced with 5.5.3), so no compare links exist for them. -->
[unreleased]: https://github.com/natrontech/container-images/compare/nginx-ingress-coraza-5.7.0...HEAD
[5.7.0]: https://github.com/natrontech/container-images/compare/nginx-ingress-coraza-5.6.3...nginx-ingress-coraza-5.7.0
[5.6.3]: https://github.com/natrontech/container-images/compare/nginx-ingress-coraza-5.6.1...nginx-ingress-coraza-5.6.3
[5.6.1]: https://github.com/natrontech/container-images/compare/nginx-ingress-coraza-5.6.0...nginx-ingress-coraza-5.6.1
[5.6.0]: https://github.com/natrontech/container-images/compare/nginx-ingress-coraza-5.5.4-2...nginx-ingress-coraza-5.6.0
[5.5.4-2]: https://github.com/natrontech/container-images/compare/nginx-ingress-coraza-5.5.4...nginx-ingress-coraza-5.5.4-2
[5.5.4]: https://github.com/natrontech/container-images/compare/nginx-ingress-coraza-5.5.3...nginx-ingress-coraza-5.5.4
[5.5.3]: https://github.com/natrontech/container-images/releases/tag/nginx-ingress-coraza-5.5.3
