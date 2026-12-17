# vobik design notes

These design notes explain why vobik keeps its spf guard report sorted, small and free of runtime dependencies.

Covers spf guard for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A CNAME cannot coexist with other records at the same name, so this case is handled explicitly.
