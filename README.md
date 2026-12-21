# rattle-x509

**RFC 7468 PEM**, **X.690 ASN.1 DER**, **RFC 5958 PKCS#8** private key loader, and **RFC 5280 X.509v3** multi-hop certificate chain & `RootCertStore` verifier written in pure Rattle (`x86_64-linux`, Bazel `9.3.1`).

## Features

- **RFC 7468 PEM Codec**: Multi-block PEM bundle parser and 64-column encoder (`CERTIFICATE`, `PRIVATE KEY`, `PUBLIC KEY`).
- **Definite-Length ASN.1 DER Reader & Builder**: Strict X.690 minimal-length enforcement with helpers for `SEQUENCE`, `SET`, `INTEGER`, `BIT STRING`, `OCTET STRING`, `OID`, X.509 strings, and `UTCTime`/`GeneralizedTime`.
- **RFC 5280 X.509v3 Chain Verifier (`RootCertStore`)**: Validates validity timestamps, `BasicConstraints` (`cA` & `pathLenConstraint`), `SubjectAltName` DNS wildcards, and cryptographic signatures (`Ed25519`, `ECDSA P-256 SHA-256`), plus deterministic Ed25519 CA/leaf certificate generation.
- **RFC 5958 PKCS#8 PrivateKeyInfo**: Parses and encodes `Ed25519` and `ECDSA P-256` private keys.
