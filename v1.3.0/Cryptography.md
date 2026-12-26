> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Cryptography

Qertum designs no cryptographic algorithms of its own. It combines primitives from
[BouncyCastle](https://www.bouncycastle.org/) and [.NET cryptography](https://learn.microsoft.com/en-us/dotnet/standard/security/cryptography-model)
according to published standards and IETF drafts. On Linux, .NET uses [OpenSSL](https://openssl-library.org/).

Qertum uses the [C# edition of BouncyCastle](https://github.com/bcgit/bc-csharp) (`BouncyCastle.Cryptography`)
for certificate issuance and [`System.Security.Cryptography`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography)
for operations including random number generation and key protection. The [package list](https://github.com/Qertum/qertum/blob/HEAD/Directory.Packages.props)
pins the BouncyCastle version. References to FIPS standards describe algorithms. Qertum makes no claim of FIPS validation.

## Algorithms, standards and libraries

The first column gives the exact certificate request names. A paired request produces two separate
certificates. A composite signature combines ML-DSA and a traditional signature in one certificate.
Qertum follows [revision 19 of the IETF LAMPS composite signature draft][LAMPS] for encoding,
prehashing and combining the signatures. BouncyCastle supplies the component algorithms.

| Algorithm or format | Specification | Library | Use in Qertum |
|---|---|---|---|
| `RSA` | [RFC 8017] | BouncyCastle | 2048-bit leaf and 4096-bit CA key generation |
| `ECDSA-P256` | [FIPS 186-5], [SP 800-186] | BouncyCastle | Leaf and CA signing keys |
| `ECDSA-P384` | [FIPS 186-5], [SP 800-186] | BouncyCastle | Leaf and CA signing keys |
| `ML-DSA-44` | [FIPS 204], [RFC 9881] | BouncyCastle | Leaf and CA signing keys |
| `ML-DSA-65` | [FIPS 204], [RFC 9881] | BouncyCastle | Leaf and CA signing keys |
| `ML-DSA-87` | [FIPS 204], [RFC 9881] | BouncyCastle | Leaf and CA signing keys |
| `SLH-DSA-SHA2-128S` | [FIPS 205], [RFC 9909] | BouncyCastle | Hash-based leaf and CA signing keys |
| `SLH-DSA-SHA2-128F` | [FIPS 205], [RFC 9909] | BouncyCastle | Hash-based leaf and CA signing keys |
| `SLH-DSA-SHA2-192S` | [FIPS 205], [RFC 9909] | BouncyCastle | Hash-based leaf and CA signing keys |
| `SLH-DSA-SHA2-192F` | [FIPS 205], [RFC 9909] | BouncyCastle | Hash-based leaf and CA signing keys |
| `SLH-DSA-SHA2-256S` | [FIPS 205], [RFC 9909] | BouncyCastle | Hash-based leaf and CA signing keys |
| `SLH-DSA-SHA2-256F` | [FIPS 205], [RFC 9909] | BouncyCastle | Hash-based leaf and CA signing keys |
| `ML-KEM-512` | [FIPS 203], [RFC 9935] | BouncyCastle | Leaf key encapsulation |
| `ML-KEM-768` | [FIPS 203], [RFC 9935] | BouncyCastle | Leaf key encapsulation |
| `ML-KEM-1024` | [FIPS 203], [RFC 9935] | BouncyCastle | Leaf key encapsulation |
| `HYBRID-ECDSA-P256` | [FIPS 186-5], [FIPS 204] | BouncyCastle | Paired ECDSA and ML-DSA-65 signing certificates |
| `HYBRID-ECDSA-P384` | [FIPS 186-5], [FIPS 204] | BouncyCastle | Paired ECDSA and ML-DSA-87 signing certificates |
| `PAIR-ML-DSA-44-ML-KEM-512` | [FIPS 204], [FIPS 203] | BouncyCastle | Paired signing and key encapsulation certificates |
| `PAIR-ML-DSA-65-ML-KEM-768` | [FIPS 204], [FIPS 203] | BouncyCastle | Paired signing and key encapsulation certificates |
| `PAIR-ML-DSA-87-ML-KEM-1024` | [FIPS 204], [FIPS 203] | BouncyCastle | Paired signing and key encapsulation certificates |
| `MLDSA44-RSA2048-PSS-SHA256` | [LAMPS], [RFC 8017] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA44-RSA2048-PKCS15-SHA256` | [LAMPS], [RFC 8017] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA44-Ed25519-SHA512` | [LAMPS], [RFC 8032] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA44-ECDSA-P256-SHA256` | [LAMPS], [SP 800-186] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA65-RSA3072-PSS-SHA512` | [LAMPS], [RFC 8017] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA65-RSA3072-PKCS15-SHA512` | [LAMPS], [RFC 8017] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA65-RSA4096-PSS-SHA512` | [LAMPS], [RFC 8017] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA65-RSA4096-PKCS15-SHA512` | [LAMPS], [RFC 8017] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA65-ECDSA-P256-SHA512` | [LAMPS], [SP 800-186] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA65-ECDSA-P384-SHA512` | [LAMPS], [SP 800-186] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA65-ECDSA-brainpoolP256r1-SHA512` | [LAMPS], [RFC 5639] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA65-Ed25519-SHA512` | [LAMPS], [RFC 8032] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA87-ECDSA-P384-SHA512` | [LAMPS], [SP 800-186] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA87-ECDSA-brainpoolP384r1-SHA512` | [LAMPS], [RFC 5639] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA87-Ed448-SHAKE256` | [LAMPS], [RFC 8032] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA87-RSA3072-PSS-SHA512` | [LAMPS], [RFC 8017] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA87-RSA4096-PSS-SHA512` | [LAMPS], [RFC 8017] | BouncyCastle | Composite leaf and CA signing keys |
| `MLDSA87-ECDSA-P521-SHA512` | [LAMPS], [SP 800-186] | BouncyCastle | Composite leaf and CA signing keys |
| SHA-2 | [FIPS 180-4] | BouncyCastle and .NET | Signature digests and certificate fingerprints |
| SHAKE256 | [FIPS 202] | BouncyCastle | Composite prehash with Ed448 |
| AES-256-GCM | [SP 800-38D] | .NET | Local file and TPM-backed secret protection |
| PKCS#12 | [RFC 7292], [RFC 8018] | BouncyCastle | Qertum packages keys and certificates for PFX export using PBKDF2 and AES-256-CBC for the key |
| X.509 and CRLs | [RFC 5280] | BouncyCastle and .NET | BouncyCastle builds certificates and revocation lists. .NET also reads certificates. |
| PKCS#10 | [RFC 2986] | BouncyCastle | Certificate signing requests |
| OCSP | [RFC 6960] | BouncyCastle | Certificate status requests and responses |
| ACME | [RFC 8555] | .NET and BouncyCastle | Qertum verifies signed requests and processes CSRs for automated enrollment |
| EST | [RFC 7030] | .NET and BouncyCastle | Qertum accepts enrollment requests over TLS and returns certificate bundles |

## Interoperability

Qertum's post-quantum compatibility matrix tests certificates with OpenSSL 3.x, Go and
BouncyCastle Java on ARM64 and x86_64. Support varies by algorithm, library version and operation.
Check that your clients can verify the issuer signature as well as use the leaf key.
See [Post-quantum readiness](/Qertum/qertum/wiki/v1.3.0/Post-Quantum-Readiness) for TLS and deployment limits.

[LAMPS]: https://datatracker.ietf.org/doc/html/draft-ietf-lamps-pq-composite-sigs-19
[FIPS 180-4]: https://doi.org/10.6028/NIST.FIPS.180-4
[FIPS 186-5]: https://doi.org/10.6028/NIST.FIPS.186-5
[FIPS 202]: https://csrc.nist.gov/pubs/fips/202/final
[FIPS 203]: https://csrc.nist.gov/pubs/fips/203/final
[FIPS 204]: https://csrc.nist.gov/pubs/fips/204/final
[FIPS 205]: https://csrc.nist.gov/pubs/fips/205/final
[RFC 2986]: https://www.rfc-editor.org/rfc/rfc2986.html
[RFC 5280]: https://www.rfc-editor.org/rfc/rfc5280.html
[RFC 5639]: https://www.rfc-editor.org/rfc/rfc5639.html
[RFC 6960]: https://www.rfc-editor.org/rfc/rfc6960.html
[RFC 7030]: https://www.rfc-editor.org/rfc/rfc7030.html
[RFC 7292]: https://www.rfc-editor.org/rfc/rfc7292.html
[RFC 8017]: https://www.rfc-editor.org/rfc/rfc8017.html
[RFC 8018]: https://www.rfc-editor.org/rfc/rfc8018.html
[RFC 8032]: https://www.rfc-editor.org/rfc/rfc8032.html
[RFC 8555]: https://www.rfc-editor.org/rfc/rfc8555.html
[RFC 9881]: https://www.rfc-editor.org/rfc/rfc9881.html
[RFC 9909]: https://www.rfc-editor.org/rfc/rfc9909.html
[RFC 9935]: https://www.rfc-editor.org/rfc/rfc9935.html
[SP 800-186]: https://csrc.nist.gov/pubs/sp/800/186/final
[SP 800-38D]: https://doi.org/10.6028/NIST.SP.800-38D
