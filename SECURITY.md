# Security

Report security issues privately through
[GitHub private vulnerability reporting](https://github.com/super-trace/stcli-releases/security/advisories/new),
not as a public issue.

## In scope

- A state-changing command that runs without approval, or with a weaker
  confirmation than its classification requires.
- SSH keys, passwords, or agent material leaving your machine.
- A way for the backend or the model to bypass the approval gate.
- Tampered or unverifiable release artifacts, or installer flaws.

## Out of scope

- Commands you approved yourself.
- Device-side vulnerabilities in the equipment stcli connects to.

## Release signing

Every release's `checksums.txt` is signed with this ECDSA P-256 key; the
signature is `checksums.txt.sig`. stcli's auto-update installs only releases
that verify against it. To check a download yourself, see
[Verify a download](docs/install.md#verify-a-download).

```text
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEkxq9HdQ6nq56pbJcW/7pUQLG0W5z
lHJHVQE95mRv79LUne3P3U/2EzYh0u+KQ0cwYMcMsUpUw2TaCLbxRlKQHA==
-----END PUBLIC KEY-----
```

SHA-256 of the key (DER): `f315ab6f7a6dac1a9b2302b2f6f33d07868779832117f860aa94efad58462a9c`

## Supported versions

Only the latest release. stcli updates itself unless `STCLI_NO_AUTO_UPDATE`
is set.
