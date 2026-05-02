# Gramota

> *гра́мота* — the Slavic word for an official charter or certificate of authority.
> Tsars issued *grammoty* of nobility. Schools issue *grammoty* of graduation.
> Today, governments issue digital *grammoty* under eIDAS. **This SDK builds them.**

The TypeScript SDK for the **EU Digital Identity Wallet (EUDIW)**.
Verify, issue, and integrate EUDIW credentials in 20 lines of code.

---

## Repos

| Repo | What |
|---|---|
| **[gramota](https://github.com/gramota-org/gramota)** | The OSS SDK monorepo — 13 packages, 524+31 tests, EU-live verified |

---

## Why

The EU Digital Identity Wallet is mandatory by **2027**. Every regulated digital
business — banks, telcos, fintech, age-gated commerce — needs to integrate.

The existing identity SDKs are heavy, Kotlin-first, and built for identity
specialists. Gramota is **TypeScript-native, opinionated, and built for the
millions of web developers** who'd otherwise have to read 80 pages of
EU ARF documentation just to verify a holder.

```ts
import { Verifier } from "@gramota/verifier";

const verifier = new Verifier({ audience: "https://my-bank.com", issuerKey });
const result = await verifier.verify(presentationToken, { nonce });
if (result.ok) console.log(result.claims);  // { given_name: "Greta", ... }
```

Every wire-format check, every spec corner. **Live-tested against the EU
Commission's reference infrastructure** (`dev.issuer-backend.eudiw.dev`,
`dev.verifier-backend.eudiw.dev`).

---

## Standards covered

OID4VCI · OID4VP (incl. 2.0 with DCQL) · SD-JWT-VC · DCQL · DIF Presentation
Exchange v2 · IETF Token Status List · PAR · DPoP · PKCE · JOSE · x5c chain
validation · eIDAS 2 / EUDIW (EU Reg. 2024/1183).

---

## Status

- ✅ **Phase 0** (foundation) — done
- 🟡 **Phase 1** (public launch) — in progress
- 🗓 **Phase 2** (downstream) — WordPress / Shopify / Stripe Connect integrations

---

Apache 2.0 · Built in Sofia · Sold to the world in English.
