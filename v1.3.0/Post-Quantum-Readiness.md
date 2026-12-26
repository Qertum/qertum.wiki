> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Post-quantum readiness

**Qertum can issue post-quantum certificates. Its own authentication and distribution still depend on classical signatures.** This assessment covers the supplied deployment layouts as reviewed on 14 December 2026. A particular installation needs its own evidence.

Start with information that must stay secret for years. Someone can record classical TLS traffic today and try to decrypt it later. Key downloads, passwords and recovery material deserve priority. A future ability to forge signatures presents a different risk to trust anchors, login tokens and software updates. [NIST explains the threat and the role of symmetric keys](https://csrc.nist.gov/Projects/post-quantum-cryptography/faqs).

See [Cryptography](/Qertum/qertum/wiki/v1.3.0/Cryptography) for the standards and libraries behind each certificate type.

## Where protection ends

| Boundary | Current exposure | Action today |
|---|---|---|
| Web, identity, API and command-line access | A TLS proxy determines the public handshake. HTTP backend traffic can carry passwords, bearer tokens and exported keys. | Keep backend ports private. Protect every network hop and check the proxy separately from its upstream connection. |
| ACME and EST | ACME account signatures use RSA or ECDSA even for a post-quantum request. HTTP exposes the exchange. EST uses TLS in the multi-container layout. Basic credentials and client certificates depend on that connection. | Use native ACME TLS where supported. Keep the signed URL intact. Check EST server and client authentication independently. See [TLS and Reverse Proxy](/Qertum/qertum/wiki/v1.3.0/TLS-and-Reverse-Proxy). |
| Login and authorization | Built-in identity signs with RSA and uses RSA to wrap encryption keys for protected grants. API access tokens are signed and readable. | Keep access tokens short-lived (default ten minutes). Protect discovery, signing keys, cookies and refresh tokens. Check an [external provider](/Qertum/qertum/wiki/v1.3.0/Identity-Providers) separately. |
| Issuance and revocation | A classical issuer can undermine a post-quantum leaf. Clients can choose the classical certificate of a pair. | Check the entire path, including the trust anchor, CRLs and OCSP responses. Review template overrides and exceptions to [PQC enforcement](/Qertum/qertum/wiki/v1.3.0/Web-UI-Post-Quantum). |
| Stored secrets and backups | The default file key and protected data can travel in the same backup. The archive itself has no encryption. CLI session files and raw key downloads also need protection. | Encrypt archives separately with an independently held key. Restrict access to the data volume, CLI profile and exports. Test [recovery](/Qertum/qertum/wiki/v1.3.0/Backup-and-Restore) before changing custody. |
| Integrations | OIDC, webhooks, Slack, SMTP, update checks, telemetry and cache connections have separate trust boundaries. | Inventory enabled destinations. Require authenticated encryption across networks, use mandatory TLS for mail, and verify webhook HMACs with high-entropy shared secrets. Keep unprotected listeners isolated. |
| Software and audit history | Release verification relies on classical signing keys. Audit hash chains need a trusted reference outside the writer. | Continue [verifying release signatures](/Qertum/qertum/wiki/v1.3.0/Verify-a-Release). Store [audit checkpoints](/Qertum/qertum/wiki/v1.3.0/CLI-Access-and-Audit) independently and protect their delivery. |

### Check proxy limits before changing token algorithms

An isolated ML-DSA-65 trial produced a 4,765-byte bearer header value and a 13,124-byte Cookie value with only two saved tokens. The default nginx response buffer returned 502 during cookie issuance. Built-in login still uses RSA. Before changing an external provider, verify reader support and test sign-in, API calls and refresh through every proxy with realistic roles and claims. Check both the combined Set-Cookie response and the single Cookie request field. Cookie chunking alone cannot reduce that request field.

## Check a TLS connection

Testing the pinned Linux runtime on ARM64 and emulated AMD64 found that Kestrel and the .NET HTTP client negotiated the hybrid group `X25519MLKEM768` with compatible OpenSSL peers by default. A classical-only client also connected using `X25519`. These results describe the runtime. They do not establish which group a deployed service, browser or proxy uses.

With OpenSSL 3.5 or later, substitute your actual host, port and trust bundle. Run once with defaults to see the negotiated group.

```sh
openssl s_client -connect ca.example.com:8082 -servername ca.example.com \
  -verify_hostname ca.example.com -verify_return_error -CAfile trust.pem </dev/null
```

Check certificate verification and look for the negotiated group. Repeat with `-tls1_3 -groups X25519MLKEM768` to test hybrid support, then with `-tls1_3 -groups X25519` to detect classical fallback. A forced hybrid success alone says nothing about defaults. TLS 1.3 and the cipher suite alone do not identify the group. A hybrid exchange protects session secrets while the certificate signature still determines peer authentication.

Record the endpoint, client version, date, group and certificate path for each hop. Check actual client sessions in proxy or client diagnostics. [Firefox policy](https://firefox-admin-docs.mozilla.org/reference/policies/postquantumkeyagreementenabled/) and [OpenSSL group settings](https://docs.openssl.org/3.5/man3/SSL_CTX_set1_curves/) can change negotiation. Mark any unobserved path as unknown.

## Move a classical CA to a new trust anchor

1. Inventory clients, current chains, enrollment methods and revocation checks. Test trust installation and validation on representative devices first.
2. Create a separate [issuer hierarchy](/Qertum/qertum/wiki/v1.3.0/Web-UI-Issuers-and-Trust) using ML-DSA-65 where supported. Use a composite only after testing every verifier. ML-KEM performs key establishment and cannot sign a CA certificate.
3. Distribute the new trust anchor through an authenticated channel and verify its fingerprint independently. Keep the old path available during a bounded transition.
4. Reissue and deploy certificates. Check which path clients actually select and whether they validate revocation responses. A cross-signature from the old root still depends on that root.
5. Stop classical issuance, retire exceptions and remove old trust after dependencies have migrated. Preserve required revocation service and recovery access throughout the transition.

An installation that still accepts a classical path or lacks evidence for a required dependency cannot claim end-to-end post-quantum protection.
