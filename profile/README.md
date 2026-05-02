# Gramota

> *гра́мота* — the Slavic word for an official charter or certificate of authority.
> Tsars issued *grammoty* of nobility. Schools issue *grammoty* of graduation.
> Today, governments issue digital *grammoty* under eIDAS. **This SDK builds them.**

The TypeScript SDK for the **EU Digital Identity Wallet (EUDIW)**.
Verify, issue, and integrate EUDIW credentials in 20 lines of code.

[![npm](https://img.shields.io/npm/v/@gramota/verifier?label=%40gramota%2Fverifier&color=cb3837&logo=npm)](https://www.npmjs.com/package/@gramota/verifier)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](https://github.com/gramota-org/gramota/blob/main/LICENSE)
[![Provenance](https://img.shields.io/badge/npm-provenance%20signed-blue?logo=sigstore)](https://www.npmjs.com/package/@gramota/verifier)

```bash
npm install @gramota/verifier
```

```ts
import { Verifier } from "@gramota/verifier";

const verifier = new Verifier({ audience: "https://my-bank.com", issuerKey });
const result = await verifier.verify(presentationToken, { nonce });
if (result.ok) console.log(result.claims);  // { given_name: "Greta", ... }
```

---

## Repos

| Repo | What |
|---|---|
| **[gramota](https://github.com/gramota-org/gramota)** | The OSS SDK monorepo — 12 packages, 524+31 tests, EU-live verified |

## Published packages

All on the [`@gramota` npm org](https://www.npmjs.com/org/gramota):

- **High-level**: [`@gramota/verifier`](https://www.npmjs.com/package/@gramota/verifier) · [`@gramota/issuer`](https://www.npmjs.com/package/@gramota/issuer) · [`@gramota/holder`](https://www.npmjs.com/package/@gramota/holder)
- **Protocol**: [`@gramota/oid4vp`](https://www.npmjs.com/package/@gramota/oid4vp) · [`@gramota/oid4vci`](https://www.npmjs.com/package/@gramota/oid4vci) · [`@gramota/presentation-exchange`](https://www.npmjs.com/package/@gramota/presentation-exchange) · [`@gramota/dcql`](https://www.npmjs.com/package/@gramota/dcql)
- **Crypto / credentials**: [`@gramota/jose`](https://www.npmjs.com/package/@gramota/jose) · [`@gramota/sd-jwt`](https://www.npmjs.com/package/@gramota/sd-jwt) · [`@gramota/credential-format`](https://www.npmjs.com/package/@gramota/credential-format)
- **Trust & revocation**: [`@gramota/trust`](https://www.npmjs.com/package/@gramota/trust) · [`@gramota/status-list`](https://www.npmjs.com/package/@gramota/status-list)

Every published tarball ships with a **signed provenance attestation** linking it to a specific GitHub commit (Sigstore transparency log).

---

## Why

The EU Digital Identity Wallet is mandatory by **2027**. Every regulated digital
business — banks, telcos, fintech, age-gated commerce — needs to integrate.

The existing identity SDKs are heavy, Kotlin-first, and built for identity
specialists. Gramota is **TypeScript-native, opinionated, and built for the
millions of web developers** who'd otherwise have to read 80 pages of
EU ARF documentation just to verify a holder.

Live-tested against the EU Commission's reference infrastructure
(`dev.issuer-backend.eudiw.dev`, `dev.verifier-backend.eudiw.dev`).

## Standards covered

OID4VCI · OID4VP (incl. 2.0 with DCQL) · SD-JWT-VC · DCQL · DIF Presentation
Exchange v2 · IETF Token Status List · PAR · DPoP · PKCE · JOSE · x5c chain
validation · eIDAS 2 / EUDIW (EU Reg. 2024/1183).

---

## Status

- ✅ **Phase 0** (foundation) — done
- 🟡 **Phase 1** (public launch) — ✅ npm published, ⏳ docs site, ⏳ blog
- 🗓 **Phase 2** (downstream) — WordPress / Shopify / Stripe Connect integrations

---

Apache 2.0 · Built in Sofia · Sold to the world in English.
