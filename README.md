# CertChain - Blockchain-Based Academic Certificate Verification

CSCI2730 Introduction to Blockchain, development stream project.
Team: Beh Jia Xin (1155283623) and Nguyen Le Thanh Nguyen (1155227835).

Traditional academic certificate verification relies on university databases or manual confirmation, making the process time-consuming and difficult for external parties to verify independently. Furthermore, certificates can be forged or altered, creating a need for a secure and reliable verification system that ensures certificate authenticity and detects unauthorised modifications.

CertChain lets universities issue academic certificates that anyone can verify without having to trust the
university's own database. When a certificate is issued, the SHA-256 hash of the PDF is stored in an Ethereum smart
contract. To verify a certificate, the verifier's browser hashes the file and compares it with the record on-chain.
Changing even one character in the PDF changes the hash, so edited or forged certificates are detected.

There are four kinds of users. The platform admin registers and deactivates universities. A university issues
certificates (one at a time or from a CSV file), and can search and revoke the ones it issued. A student signs up,
sees their certificates with the current status, downloads the PDF and shares a link or QR code. Anyone can act as a
verifier by uploading a PDF or scanning the QR code.

## Architecture

```mermaid
flowchart LR
  subgraph Browser["Browser (React + ethers.js)"]
    UI[Verify / Student / Institution UI]
    PDF[jsPDF + QR code<br/>SHA-256 hashing]
  end
  MM[MetaMask wallet]
  SC[(CertificateRegistry<br/>Solidity smart contract)]
  API[Records service<br/>Node.js / Express]
  FS[(PDF files +<br/>personal data)]

  UI --> PDF
  UI -- "issue / revoke tx (signed)" --> MM --> SC
  UI -- "free view calls: verify, read events" --> SC
  UI -- "upload PDF + details, student login" --> API
  API -- "checks issuer, hash, studentIdHash" --> SC
  API --> FS
```

The contract only stores the certificate ID, the PDF hash, a hash of the student ID, the degree title, the issuer
and timestamps. Names, e-mails and the PDF files are kept by the backend instead, since anything on a public
blockchain stays there forever. The backend checks every upload against the contract before saving it, so it cannot
be used to make a fake certificate look valid.

A verification gives one of four results: Authentic (hash matches and not revoked), Invalid (the file was changed),
Revoked (the university cancelled it) or Not found (no record).

## Features

- Only wallets registered as universities can issue certificates
- Certificate PDF with a QR code, generated and hashed in the browser
- Transaction hash, block and gas shown as proof of issuance
- Search issued certificates and revoke them with a reason
- Student accounts, certificate list and PDF download
- Verification by uploading the PDF or scanning the QR code
- Extras: duplicate ID/file prevention, multiple universities, batch issuance of up to 50 certificates in one
  transaction, verification history recorded on-chain, and a small tool to simulate a forged PDF

## Running the project

You need Node.js 18 or newer and a browser with the [MetaMask](https://metamask.io) extension.

```bash
npm run setup      # install dependencies for blockchain/, backend/ and frontend/
npm run chain      # terminal 1: local Hardhat chain on port 8545
npm run deploy     # terminal 2: deploy the contract and register the demo universities
npm run backend    # terminal 2: backend on http://localhost:4000
npm run frontend   # terminal 3: web app on http://localhost:5173
```

These also work in PowerShell. You can optionally copy `backend/.env.example` to `backend/.env` and set your own
`JWT_SECRET`.

### MetaMask setup

Add a network called Hardhat Local with RPC URL `http://127.0.0.1:8545`, chain ID `31337` and currency ETH (the app
will also offer to add it for you). Then import the test accounts that `npm run chain` prints. After
`npm run deploy` they have these roles:

| Account | Role |
| --- | --- |
| #0 `0xf39F...2266` | Platform admin |
| #1 `0x7099...79C8` | The Chinese University of Hong Kong |
| #2 `0x3C44...93BC` | Demo Partner University |
| #3 `0x90F7...b906` | Not registered (use it as a verifier) |

These are Hardhat's public test keys, so never send real money to them.

## How to use it

1. Open Institution, connect account #1 (CUHK) and go to Issue. Fill in a student and click Issue on blockchain,
   sign the login message and confirm the transaction. Then download the PDF.
2. Open Student and create an account with the same student ID and e-mail. The certificate should show as Valid.
3. Open Verify and drop the PDF in. The result should be Authentic.
4. To try a forged certificate, change some text in the PDF with the tamper tool and verify the new file. It should
   come back as Invalid.
   ```bash
   npm run tamper -- path/to/CUHK-2026-XXXXXX.pdf "Old text" "New text"
   ```
5. In Certificates, revoke the certificate with a reason and verify it again. It now shows Revoked.
6. In Batch issue, upload `docs/sample-batch.csv` to issue five certificates in one transaction.
7. Switch to account #2: it only sees its own certificates and cannot revoke CUHK's. Account #0 (admin) sees all of
   them and can register account #3 as a new university under Institutions.

To scan the QR code with a phone, open the app using your computer's LAN IP (for example
`http://192.168.1.20:5173`) before issuing, or set `VITE_PUBLIC_APP_URL` in `frontend/.env`.

## Smart contract

The contract is `blockchain/contracts/CertificateRegistry.sol` (Solidity 0.8.24 with OpenZeppelin 5). The admin uses
`addInstitution` and `deactivateInstitution`, universities use `issueCertificate`, `issueCertificatesBatch` and
`revokeCertificate`, and anyone can call `verifyCertificate`, `verifyByHash` or `getCertificate` for free.
`recordVerification` is optional and saves a verification on-chain.

Run the 23 unit tests with:

```bash
npm test
```

## Project structure

```
blockchain/      contract, tests and deploy script (Hardhat)
backend/src/     Express server: student login, wallet sign-in, PDF storage
frontend/src/    React app (lib/ talks to the contract and backend, pages/ and components/ are the UI)
tools/           tamper-pdf.mjs, used to simulate a forged certificate
docs/            sample CSV for batch issuance
```

## Design notes

The PDF is generated once and the exact same bytes are hashed, stored and given to the student, which is why any
later edit is detected. Only hashes go on-chain, and the backend holds no private key and re-checks everything
against the contract. Universities can only revoke their own certificates.

One limitation is that student IDs are hashed without a salt, so a short ID could be guessed by trying every value.
A per-student salt or zero-knowledge proofs would fix this, and the PDFs could be stored encrypted on IPFS instead of
on our server.

## Common problems

- "Smart contract not deployed" banner: run `npm run deploy` while `npm run chain` is running, then reload.
- `Nonce too high` in MetaMask after restarting the chain: go to Settings, Advanced, Clear activity tab data.
- After restarting `npm run chain` everything on the chain is gone, so deploy again and restart the backend. Delete
  `backend/data` too if you want to clear the old records (this also deletes student accounts).

## AI Usage Declaration

AI tools were used as supporting tools during this project.

- **Project ideas and design:** Developed by our team.
- **Code development:** AI was used to assist with coding, debugging, troubleshooting and understanding technical concepts.
- **Documentation:** AI was used to rephrase and improve the grammar and clarity of content originally written by our team.

All AI-assisted outputs were reviewed and tested by our team.
