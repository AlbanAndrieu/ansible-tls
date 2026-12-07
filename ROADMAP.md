# CRYPTO-01 / H13
- [x] Optional source certificate validation before copying any TLS artifacts: chain, validity, hostname and OpenSSL auth_level >=2. Enable with `tls_verify_public_material=true` after reviewing CA bundle and SAN. Never log cert/key contents.
- [ ] Inventory public cert metadata, expiry and algorithm as private CBOM linked to [H13](https://github.com/AlbanAndrieu/nabla-compose/pull/542); classify KEX and signatures separately from certificate verification. Runtime NOT_RUN; no automatic certificate renewal or rotation.
- [ ] Canary tests with weak/expired/untrusted and correct certificates, both local/remote sources; rollback without replacing valid material.
