# Security Policy

Atrium is deprecated and no longer maintained. No version receives security fixes, and
reports are not being handled.

## Verifying releases

Every release is built by GitHub Actions with a pinned, auditable workflow.
Release artifacts can be verified two complementary ways. Both anchor to
`checksums.txt`, which lists the digest of every archive.

### 1. Build provenance (SLSA, GitHub-native)

Each artifact carries a signed provenance attestation tying it to the exact
workflow run that produced it. Verify with the GitHub CLI:

```bash
gh attestation verify atrium_<version>_<os>_<arch>.tar.gz --repo ZviBaratz/atrium
```

### 2. Keyless signature (Sigstore / cosign)

`checksums.txt` is signed with [cosign](https://github.com/sigstore/cosign)
keyless signing. The signature (`checksums.txt.sig`) and the ephemeral signing
certificate (`checksums.txt.pem`) are attached to each release.

```bash
cosign verify-blob \
  --certificate checksums.txt.pem \
  --signature checksums.txt.sig \
  --certificate-identity-regexp 'https://github.com/ZviBaratz/atrium/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  checksums.txt

# Then confirm your downloaded artifact matches the verified checksums:
sha256sum --check --ignore-missing checksums.txt
```

A Software Bill of Materials (SBOM) is published alongside each archive for
dependency auditing.
