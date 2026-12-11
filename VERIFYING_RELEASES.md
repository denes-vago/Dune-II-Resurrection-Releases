# Verifying DUNE II: Resurrection releases

DUNE II: Resurrection release artifacts are signed by the project-owned RSA release key for
**Dennis T. Vago**.
The certificate is self-signed. It proves continuity between releases signed with the same key;
it is not certified by Apple, Microsoft, or another certificate authority.

The release contains:

- the platform package;
- a matching `.sig` detached signature;
- `SHA256SUMS` and `SHA256SUMS.sig`;
- `dennis-t-vago-release-certificate.pem`;
- `dennis-t-vago-release-public-key.pem`.

Verify the checksum manifest:

```sh
openssl dgst -sha256 \
  -verify dennis-t-vago-release-public-key.pem \
  -signature SHA256SUMS.sig \
  SHA256SUMS
```

Verify an individual package by replacing `<package>`:

```sh
openssl dgst -sha256 \
  -verify dennis-t-vago-release-public-key.pem \
  -signature <package>.sig \
  <package>
```

Compare the certificate SHA-256 fingerprint with the fingerprint recorded below and published on
the [public project page](https://github.com/denes-vago/Dune-II-Resurrection-Releases):

```text
96:0C:C7:80:33:D0:DB:20:B1:61:95:61:AB:DB:F1:FA:36:BA:DB:5E:52:FB:D9:F1:C7:80:CB:F2:3A:C0:D7:AA
```
