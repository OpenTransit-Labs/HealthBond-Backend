# 🌍 HealthBond Backend

HealthBond decentralized vaccination verification platform built on Stellar blockchain technology.

The backend powers:

* vaccination credential issuance
* DID identity management
* QR verification
* issuer governance
* encrypted storage workflows
* blockchain anchoring
* revocation systems

Immunova combines public health infrastructure with decentralized identity and verifiable credentials to create secure, tamper-proof vaccination verification.

---

# ✨ Core Features

## Credential Management

* Issue vaccination credentials
* Revoke compromised credentials
* Verify credential authenticity
* Track vaccine batches
* Generate QR verification payloads

---

## Identity & Authentication

* DID-based identity system
* Wallet signature authentication
* Role-based access control
* Guardian delegation support

---

## Blockchain Integration

* Stellar integration
* Soroban smart contract interaction
* Credential hash anchoring
* On-chain revocation verification

---

## Security Features

* Encrypted metadata handling
* Secure IPFS uploads
* Signature verification
* Verification audit logs
* Issuer validation

---

# 🏗 Tech Stack

## Core Backend

* Node.js
* NestJS
* TypeScript

---

## Database

* PostgreSQL
* Prisma ORM

---

## Blockchain

* Stellar SDK
* Soroban SDK

---

## Storage

* IPFS
* Pinata SDK

---

## Authentication

* JWT
* Wallet signature verification
* Passport.js

---

## Queue & Background Jobs

* Redis
* BullMQ

---

## Validation

* Zod
* class-validator

---

# 📂 Project Structure

```bash id="v5r82r"
backend/
│
├── src/
│   ├── auth/
│   ├── users/
│   ├── issuers/
│   ├── credentials/
│   ├── verification/
│   ├── qr/
│   ├── blockchain/
│   ├── ipfs/
│   ├── did/
│   ├── governance/
│   ├── analytics/
│   ├── notifications/
│   ├── common/
│   ├── config/
│   └── utils/
│
├── prisma/
├── contracts/
├── scripts/
├── tests/
├── docker/
├── .env
├── package.json
└── README.md
```

---

# 🔐 Authentication Architecture

HealthBond uses wallet-based authentication.

## Login Flow

```text id="jlwm6u"
User connects Stellar wallet
        ↓
Backend generates nonce
        ↓
User signs nonce
        ↓
Backend verifies signature
        ↓
JWT token issued
```

---

# 🪪 Credential Issuance Flow

```text id="1r6sy0"
Issuer submits vaccine record
        ↓
Backend validates issuer
        ↓
Credential metadata encrypted
        ↓
Uploaded to IPFS
        ↓
Hash generated
        ↓
Hash anchored on Stellar
        ↓
QR payload generated
        ↓
Credential issued
```

---

# 📱 Verification Flow

```text id="g3j6sq"
Verifier scans QR
        ↓
Backend extracts payload
        ↓
Validate issuer signature
        ↓
Check blockchain hash
        ↓
Check revocation registry
        ↓
Return verification result
```

---

# 🧠 DID Identity Model

## DID Format

```text id="8l59x5"
did:stellar:wallet_address
```

Example:

```text id="vbwzyj"
did:stellar:GABCD123456789
```

---

# 🔑 User Roles

## Super Admin

* system governance
* issuer approvals
* emergency revocations

---

## Regional Admin

* regional hospital management
* local issuer approvals

---

## Issuer

* hospitals
* clinics
* NGOs
* laboratories

---

## Verifier

* airports
* schools
* border agencies

---

## Patient

* credential owner
* QR presenter

---

# ⚙️ Environment Variables

Create a `.env` file:

```env id="bhzb93"
PORT=5000

DATABASE_URL=

JWT_SECRET=

REDIS_URL=

STELLAR_NETWORK=testnet
STELLAR_SECRET_KEY=

PINATA_API_KEY=
PINATA_SECRET_API_KEY=

ENCRYPTION_SECRET=
```

---

# 🚀 Getting Started

# 1. Clone Repository

```bash id="7snvcg"
git clone https://github.com/yourusername/immunova-backend.git
```

---

# 2. Install Dependencies

```bash id="jlwmk6"
npm install
```

---

# 3. Configure Environment

Create `.env`.

---

# 4. Run Database Migrations

```bash id="dz5xyj"
npx prisma migrate dev
```

---

# 5. Start Redis

```bash id="jfz95u"
docker-compose up redis
```

---

# 6. Run Development Server

```bash id="vfcd1j"
npm run start:dev
```

---

# 🧪 Scripts

```bash id="lw3g1n"
npm run start:dev
npm run build
npm run start:prod
npm run lint
npm run test
```

---

# 🗄 Database Tables

## Core Tables

* users
* issuers
* vaccine_credentials
* revocations
* vaccine_batches
* verification_logs
* audit_logs

---

# 🔗 API Modules

## Auth Module

Handles:

* wallet authentication
* JWT issuance
* signature validation

---

## Issuer Module

Handles:

* issuer registration
* issuer verification
* governance approval

---

## Credential Module

Handles:

* vaccine credential issuance
* metadata generation
* revocation logic

---

## Verification Module

Handles:

* QR verification
* blockchain verification
* revocation checks

---

## Blockchain Module

Handles:

* Soroban interaction
* Stellar transactions
* hash anchoring

---

## IPFS Module

Handles:

* encrypted uploads
* CID generation
* decentralized storage

---

# 🔐 Encryption Strategy

Sensitive medical data is encrypted before storage.

## Stored On-Chain

* credential hash
* timestamps
* issuer signature
* revocation status

---

## Stored Off-Chain

* encrypted vaccine metadata
* medical documents
* QR payload metadata

---

# 🛡 Security Practices

## Backend Security

* rate limiting
* JWT authentication
* RBAC authorization
* input validation
* encrypted IPFS uploads
* audit logging
* nonce-based wallet auth

---

# 📦 Docker Setup

## Start Services

```bash id="w5uq1u"
docker-compose up
```

---

## Services

* backend API
* PostgreSQL
* Redis

---

# ☁️ Deployment Recommendations

## Backend Hosting

* Railway
* Render
* AWS ECS
* DigitalOcean

---

## Database

* Supabase
* Neon
* AWS RDS

---

## Redis

* Upstash
* Redis Cloud

---

# 🔄 CI/CD

Recommended workflow:

1. lint
2. unit tests
3. integration tests
4. build validation
5. docker image build
6. deployment

---

# 📊 Future Backend Features

* offline verification sync
* AI fraud detection
* selective disclosure
* ZK-proof support
* multi-chain verification
* biometric integrations
* notification service
* analytics engine

---

# 🧭 Roadmap

## Phase 1

* wallet auth
* issuer registry
* credential issuance
* QR verification

---

## Phase 2

* DID integration
* revocation registry
* guardian delegation
* analytics

---

## Phase 3

* mobile support
* AI fraud detection
* offline verification
* interoperability

---

# 🤝 Contributing

We welcome contributions in:

* backend engineering
* blockchain integration
* healthcare systems
* decentralized identity
* security auditing
* DevOps

---

# 📄 License

MIT License

---

# 🌍 Vision

HealthBond aims to become a decentralized public health verification infrastructure enabling secure, privacy-preserving, and globally verifiable vaccination credentials powered by Stellar blockchain technology.
