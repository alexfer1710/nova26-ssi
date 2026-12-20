# Nova 26 — Verifiable Academic Credentials (SSI)

> Final Degree Project (TFG) · **Self-Sovereign Identity** (SSI) prototype to issue, store, present and verify university degrees without relying on a central trust server.

Nova 26 implements the SSI **trust triangle** with three web portals:

| Role | Route | What it does |
|---|---|---|
| **Issuer** (the university) | `/portal-issuer` | Registers the institution, issues signed degrees and revokes them |
| **Holder** (the student) | `/wallet-holder` | Loads their degree, chooses which data to reveal and signs a presentation |
| **Verifier** (e.g. a company) | `/verify` | Cryptographically audits the presentation and checks whether the degree has been revoked |

All cryptographic work is done **in the browser** with the Web Crypto API. Private keys are never sent to the server.

---

## Features

- **Institution registration.** The issuer generates an **Ed25519** key pair in the browser and downloads its private key. On registration, its **DID document** (`did:nova26:<prefix>`), its **Bitstring Status List** and its entry in the public trust registry (`public/registry.json`) are created.
- **Credential issuance.** Degrees are issued as **W3C Verifiable Credentials**. Each field (name, university, degree, type, average grade, date of birth) carries a random `salt` and its hash `SHA-256(value + salt)`. The issuer canonicalizes the payload (JCS), computes its hash and signs it with its private key. The student's key wallet is generated at the same time.
- **Selective disclosure.** The holder decides which data to show. Hidden fields keep only their hash, so the issuer's signature remains valid without revealing their value.
- **Verifiable presentations.** The holder signs the *Verifiable Presentation* with their own Ed25519 key, which proves that the presenter is the owner of the degree.
- **Verification.** The verifier looks up the issuer's key in the registry, recomputes the hashes of the revealed data and validates both the issuer's and the holder's signatures. It then checks the status list.
- **Revocation.** The issuer can revoke or reactivate a degree by flipping a bit in its *Bitstring Status List* (`/portal-issuer/revocation`).
- **Informational site.** Pages explaining SSI, the trust triangle, a holder's guide and the privacy side (GDPR, right to be forgotten).

## Flow

```
 Issuer (university)               Holder (student)                   Verifier
 ───────────────────               ────────────────────               ───────────
 1. Registers the institution
    → DID + status list + registry
 2. Issues the signed degree  ───►  3. Receives diploma.json + keys
                                    4. Chooses which data to reveal
                                    5. Signs the presentation   ───►  6. Checks the issuer in the registry
                                                                      7. Recomputes hashes and validates signatures
 8. (Optional) Revokes the degree ───────────────────────────────►  9. Checks the Bitstring Status List
```

## Tech stack

- **[Next.js 16](https://nextjs.org)** (App Router for pages and `pages/api` for server routes), **React 19** and **TypeScript**
- **Tailwind CSS 4**
- **Web Crypto API**: Ed25519 (key generation, signing and verification) and SHA-256
- W3C standards it is based on: *Verifiable Credentials*, *Decentralized Identifiers* (DID), *Data Integrity* and *Bitstring Status List*

## Project structure

```
app/
├── page.tsx                    # Home: what SSI is and the trust triangle
├── components/Navbar.tsx
├── portal-issuer/              # Issuer portal (registration, issuance)
│   └── revocation/             # Degree revocation
├── wallet-holder/              # Holder wallet (selective disclosure and VP signing)
├── verify/                     # Verifier portal
├── holder-guide/               # Usage guide for the holder
├── privacy-security/           # Privacy, GDPR and security
└── download/
pages/api/
├── register-institution.ts     # POST: creates the DID, the status list and the registry entry
└── revoke.ts                   # POST: sets or clears the revocation bit
public/
├── registry.json               # Trust registry: public key → institution
├── dids/                       # DID documents for each institution
└── status-lists/               # Bitstring Status Lists (0 = valid, 1 = revoked)
```

## Installation and running

Requirements: **Node.js 20+** and a modern browser with Ed25519 support in Web Crypto (recent Chrome, Edge, Firefox or Safari).

```bash
git clone https://github.com/alexfer1710/nova26-ssi.git
cd nova26-ssi
npm install
npm run dev
```

Open <http://localhost:3000>.

Other scripts:

```bash
npm run build   # production build
npm start       # serve the build
npm run lint
```

## Quick walkthrough

1. **Issuer.** Go to `/portal-issuer`, register an institution and save the private key that gets downloaded. Fill in the form and issue a degree. The diploma and the student's key wallet are downloaded.
2. **Holder.** In `/wallet-holder`, load the diploma and the wallet, tick the data you want to reveal and generate the signed presentation.
3. **Verifier.** In `/verify`, upload the presentation and review the audit result.
4. **Revocation.** In `/portal-issuer/revocation`, revoke the degree and verify it again.

## Limitations (this is a prototype)

- The trust registry, the DIDs and the status lists are stored as JSON files in `public/`, which the API routes modify on disk. In a real version they would live on a blockchain or a distributed registry. For this reason the app needs a server with a writable filesystem and does not work as-is on *serverless* hosting.
- The API routes have no authentication.
- The `did:nova26` method and the `nova26.id` URLs are fictitious.
- The proof is labelled `ecdsa-sd-2023`, but the implementation is custom: per-field salted hashes and one Ed25519 signature over the canonicalized payload. It follows the idea of that cryptosuite, not its exact specification.
- The institutions in the registry and the credential in `app/wallet-holder/data/` are test data.

## Author

Alex Fernández Pacheco · Final Degree Project
