# Caddy + Porkbun + Layer 4

Custom Caddy container image built with:

- [`caddy-dns/porkbun`](https://github.com/caddy-dns/porkbun) for [DNS verification capabilities](https://caddy.community/t/how-to-use-dns-provider-modules-in-caddy-2/8148) (see also this [blog post](https://major.io/p/caddy-porkbun/) on using Caddy with Porkbun)
- [`mholt/caddy-l4`](https://github.com/mholt/caddy-l4) for Layer 4 TCP/UDP proxying

## Container vulnerability scanning

GitHub Actions runs Trivy against the final image, covering OS packages and
compiled Go dependencies. Pull requests scan the local build without publishing;
published builds are scanned by their immutable registry digest.

Pull requests also check the custom binary's version, Porkbun and Layer 4 module
registration (`dns.providers.porkbun`, `layer4`, `layer4.handlers.proxy`), and a
Caddyfile containing both a Layer 4 TCP proxy block and a Porkbun DNS-challenge
configuration using dummy credentials. This does not issue a certificate, contact
Porkbun, or bind listening sockets; live DNS validation needs real credentials.

The **Scan published container** workflow also rescans the published `:main` image
every Monday at 15:29 UTC, resolving its digest first, so newly disclosed
vulnerabilities can be found without rebuilding. It can also be run manually.

Scans are initially report-only: all severities, including vulnerabilities without
fixes, appear in the Trivy step's Actions logs. Findings do not block releases;
scanner errors still fail the workflow. After reviewing the baseline, we can
enable a gate for fixable HIGH/CRITICAL vulnerabilities.

Trivy's Go-binary results match module versions, not necessarily reachable
vulnerable functions. Review each advisory against the built binary and deployed
configuration before claiming exploitability or accepting risk. Unfixed findings
remain visible; the scans do not use vulnerability suppressions.
