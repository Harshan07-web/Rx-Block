# RxBlock — Hybrid Blockchain Drug Traceability System

Eliminating counterfeit medications through immutable, cryptographically sealed supply chains.

## Overview

Counterfeit medication is a silent global epidemic. According to the World Health Organization (WHO), falsified and substandard medicines account for an estimated 1 in 10 medical products in low- and middle-income countries. The consequences are catastrophic:

- Patient Deaths: Patients unknowingly consume fake drugs with no active ingredient, wrong dosages, or toxic substitutes.
- Economic Damage: The global counterfeit drug market is valued at over $200 billion annually.
- Undermined Trust: When counterfeit drugs cause harm or fail to work, public trust in healthcare collapses.
- No Reliable Verification: Neither a patient nor a pharmacist has a simple, trustworthy mechanism to confirm that a drug is authentic, unexpired, or untampered with.

RxBlock is an enterprise-grade hybrid blockchain traceability system built to solve this crisis. It does not store everything on the blockchain (which would be prohibitively expensive and slow). Instead, it uses a hybrid on-chain / off-chain model combining the immutability of a public blockchain ledger with the speed and flexibility of a traditional relational database.

| Layer | Technology | What it stores | Why |
|-------|------------|----------------|-----|
| On-chain (blockchain) | Solidity / Ethereum | Batch ID, cryptographic data hash, quantity | Immutable, tamper-proof source of truth |
| Off-chain (database) | MySQL | Drug name, dates, manufacturer, GPS logs, unit status | Fast queries, rich metadata, cost-efficient |
| Decentralized storage | IPFS / Pinata | Manufacturer's medical license file | Permanent, censorship-resistant document proof |

The blockchain stores a SHA-256 cryptographic seal of the drug batch at the time of manufacture. Any tampering with the off-chain database causes the recalculated hash to not match the sealed hash on the blockchain — this mismatch is the tamper-detection mechanism.

## Real-world workflow

```text
Manufacturer → Distributor → Pharmacy → Patient
Genesis      Handoff       Retail     Verification
(Blockchain  (Ownership    (Ownership (Hash Cross-
 Sealing)     Transfer)     Transfer)  Reference)
```

### Phase 1 — Genesis (Manufacturer)

1. The manufacturer logs into the RxBlock portal using their registered Ethereum wallet address.
2. They upload their official Medical License document. The file is pinned to IPFS via Pinata, returning a permanent content hash (CID).
3. The manufacturer fills in batch details: drug name, manufacturing date, expiration date, quantity.
4. The backend generates a SHA-256 cryptographic hash of all batch data (including a UTC timestamp with microseconds stripped).
5. A Solidity smart contract is called via Web3.py, permanently recording on the blockchain: Batch ID, SHA-256 data hash, quantity.
6. The system generates one Master QR code for the shipping pallet and one unique QR code per individual strip.

### Phase 2 — Handoff (Distributor)

1. A warehouse employee scans the Master QR code on the pallet.
2. The system looks up the Batch ID on the blockchain to confirm it exists and that the current owner is the originating manufacturer's wallet.
3. The smart contract executes an ownership transfer — the batch's currentOwner is updated to the distributor's Ethereum wallet address.
4. The off-chain MySQL database logs an event record with timestamp, GPS coordinates, and distributor identity.

### Phase 3 — Retail entry (Pharmacy)

1. The pharmacist scans the package QR code upon arrival.
2. The blockchain verifies the current owner is the distributor and executes another ownership transfer to the pharmacy's wallet address.
3. The off-chain database logs the pharmacy's details, GPS location, and timestamp.
4. The batch is now locked at the pharmacy level.

### Phase 4 — Consumer verification (Patient)

1. The pharmacist's Point-of-Sale system marks that specific strip's unique ID as status: SOLD in the MySQL database.
2. The patient scans the QR code on the strip using any smartphone camera.
3. The system performs a cross-reference integrity check:
   - Fetches off-chain metadata from MySQL.
   - Recalculates the SHA-256 hash from that data using the exact original timestamp.
   - Fetches the on-chain hash from the Ethereum smart contract.
   - Compares the two hashes strictly.
4. Outcomes:
   - Verified Authentic: Hashes match, strip status is SOLD and not previously claimed.
   - Tampered / Counterfeit: Hashes do not match; off-chain data was altered.
   - Already Sold / Duplicate: Strip ID already marked sold; possible QR code duplication attack.

## Technology stack

### Backend and API

| Library | Role |
|---------|------|
| Python 3.9+ | Core programming language for all backend logic |
| FastAPI | High-performance async web framework; powers all REST API endpoints |
| Pydantic | Data validation and serialization |
| Uvicorn | ASGI server that runs the FastAPI application |

### Database (off-chain layer)

| Library | Role |
|---------|------|
| MySQL | Relational database for drug details, manufacturer info, per-unit strip tracking, GPS logs, ownership event history |
| SQLAlchemy | Python ORM that abstracts raw SQL queries |

### Blockchain (on-chain layer)

| Tool | Role |
|------|------|
| Solidity | Language for the DrugSupply.sol smart contract |
| Web3.py | Python library for interacting with the Ethereum blockchain |
| Ganache | Local Ethereum testnet for development and testing |

### Decentralized storage

| Tool | Role |
|------|------|
| IPFS | Peer-to-peer distributed file system for medical license documents |
| Pinata | Pinning service that ensures IPFS files remain accessible |

### Utility libraries

| Library | Role |
|---------|------|
| hashlib | Computes SHA-256 hashes of batch data |
| Pillow & qrcode | Generates QR code images (master pallet QR and individual strip QR) |
| python-multipart | Enables FastAPI to accept multipart form data for file uploads |
| python-dotenv | Loads environment variables from the `.env` file |

## Technical flow

### 1. Data ingestion

A `POST /batch/register` request hits the FastAPI endpoint. The request body contains drug metadata fields (validated by Pydantic) and the manufacturer's Medical License file (as multipart form data).

### 2. IPFS upload

The Medical License file binary is sent to the Pinata API, which pins the file to IPFS. Pinata returns a permanent CID (Content Identifier).

### 3. Cryptographic sealing (the SHA-256 hash)

The backend compiles a dictionary of all batch details:

```python
seal_data = {
    "batch_id": batch_id,
    "drug_name": drug_name,
    "manufacturer": manufacturer_name,
    "mfg_date": manufacturing_date,
    "exp_date": expiration_date,
    "quantity": quantity,
    "license_ipfs": ipfs_cid,
    "timestamp": utc_timestamp
}
```

Microseconds are stripped from the timestamp because MySQL's DATETIME type has a precision of 1 second by default. Stripping microseconds at generation time ensures the stored and recalculated values are always identical.

The dictionary is JSON-serialized and hashed using SHA-256 via hashlib.

### 4. On-chain transaction

Web3.py calls the `registerBatch()` function on the deployed DrugSupply.sol contract. The transaction, signed with the manufacturer's private key, writes to the blockchain: Batch ID, Data Hash, Quantity, Owner.

### 5. Off-chain storage

After the blockchain transaction confirms, the backend performs bulk inserts into MySQL: a batches table row and N rows in a units table (one per strip).

### 6. Verification

When a patient scans a strip QR code:
1. The strip_id is extracted from the QR code.
2. A `GET /verify/{strip_id}` request is made.
3. The backend fetches the strip's batch_id and full metadata from MySQL.
4. The backend fetches the dataHash from the Ethereum smart contract using the batch_id.
5. The backend recomputes the SHA-256 hash from the MySQL data using the exact same original timestamp.
6. The recomputed hash is compared against the on-chain hash.

```
Recomputed Hash == On-Chain Hash  → AUTHENTIC
Recomputed Hash != On-Chain Hash  → TAMPERED / COUNTERFEIT
Strip Status == "SOLD" (already)  → DUPLICATE QR ATTACK
```

## How to run this on your own machine

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Python | 3.9+ | Core runtime |
| MySQL Server | 8.0+ | Off-chain database |
| Ganache | Latest GUI or CLI | Local Ethereum testnet |
| Node.js & npm | 16+ | Required if compiling the Solidity contract manually via Truffle |
| Remix IDE | Browser-based | Easiest way to compile and deploy DrugSupply.sol |
| Pinata account | Free tier | For IPFS file pinning (https://pinata.cloud) |

### Step 1 — Setup the database

1. Open your MySQL client (MySQL Workbench, DBeaver, or the `mysql` CLI).
2. Create a new database:

```sql
CREATE DATABASE rx_block_db;
```

3. Note your MySQL username, password, and host (usually localhost). These go into the `.env` file in Step 3.
4. The application uses SQLAlchemy to auto-create the required tables on first run. You do not need to create tables manually.

### Step 2 — Setup the blockchain

1. Open Ganache and click Quickstart (Ethereum). This spins up a local blockchain with 10 pre-funded accounts.
2. Note the RPC Server URL displayed at the top (typically `http://127.0.0.1:7545`).
3. Click the key icon next to the first account and copy its Private Key.
4. Deploy the smart contract:
   - Open Remix IDE (https://remix.ethereum.org) in your browser.
   - Create a new file named `DrugSupply.sol` and paste the contract code.
   - In the Solidity Compiler tab, select a version compatible with the contract and set the EVM version to `paris`.
   - Compile the contract.
   - In the Deploy & Run Transactions tab, change the Environment to `Custom - External Http Provider` and enter your Ganache RPC URL.
   - Click Deploy.
5. After deployment, copy the Contract Address and the Contract ABI.
6. Save the ABI as a file named `abi.json` in the root directory of the project.

### Step 3 — Environment variables

Create a `.env` file in the root of the project directory. Never commit this file to version control.

```env
# Blockchain configuration
RPC_URL=http://127.0.0.1:7545
PRIVATE_KEY=your_ganache_private_key_here
CONTRACT_ADDRESS=your_deployed_contract_address_here

# Database configuration
DATABASE_URL=mysql+pymysql://your_mysql_username:your_mysql_password@localhost/rx_block_db

# IPFS / Pinata configuration
PINATA_API_KEY=your_pinata_api_key_here
PINATA_SECRET_KEY=your_pinata_secret_api_key_here
```

Where to get Pinata keys: sign up at https://pinata.cloud → API Keys → New Key → Enable `pinFileToIPFS` permission → Generate. Copy the API Key and API Secret.

### Step 4 — Install dependencies

Navigate to the project root directory and run:

```bash
pip install fastapi uvicorn sqlalchemy pymysql web3 pydantic python-multipart pillow qrcode python-dotenv
```

| Package | Purpose |
|---------|---------|
| fastapi | The web framework powering the API |
| uvicorn | The ASGI server that runs FastAPI |
| sqlalchemy | ORM for MySQL interactions |
| pymysql | MySQL driver used by SQLAlchemy |
| web3 | Ethereum / blockchain interaction library |
| pydantic | Request body validation |
| python-multipart | File upload support in FastAPI |
| pillow | Image processing for QR code generation |
| qrcode | QR code generation library |
| python-dotenv | Loads variables from the `.env` file |

### Step 5 — Run the server

Start the FastAPI server with hot-reload enabled:

```bash
uvicorn main:app --reload
```

You will see output like:

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

Access the API:

| Interface | URL |
|-----------|-----|
| Swagger UI (interactive docs) | http://127.0.0.1:8000/docs |
| ReDoc (alternative docs) | http://127.0.0.1:8000/redoc |
| Raw OpenAPI schema | http://127.0.0.1:8000/openapi.json |

Use Swagger UI to test all endpoints interactively — register a batch, transfer ownership, and verify a strip — without needing a frontend or Postman.

### Step 6 — Run the frontend (optional)

A static web frontend is provided in the `web-frontend/` directory. It contains `index.html`, `script.js`, and `style.css` and communicates with the FastAPI backend. Open `web-frontend/index.html` in a browser or serve it with any static file server. Point it at your backend URL (default `http://127.0.0.1:8000`).

## Project structure

```
Rx-Block/
│
├── backend/              FastAPI backend
│   └── main.py           App entry point with auth and batch endpoints
│
├── ipfs/                 IPFS-related files
│   └── sample_payloads.json
│
├── scripts/              Utility scripts
│   ├── deploy.py
│   ├── generate_contributors.py
│   └── test_flow.py
│
├── web-frontend/         Static web frontend
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── ARCHITECTURE.md       Detailed architecture documentation
├── CONTRIBUTORS.md       Contributors list
├── requirements.txt      Python dependencies
├── .env                  Environment variables (create locally, never commit)
├── abi.json              Smart contract ABI (generate after deployment, never commit)
├── .gitignore
├── LICENSE
└── README.md
```

## License

This project is licensed under the MIT License.

## Author

Harshan — https://github.com/Harshan07-web

---

### Items you may want to add

- The `web-frontend/` directory is a static HTML/JS frontend. Add a README inside `web-frontend/` explaining how to connect it to the backend and which API endpoints it consumes.
- Add a `docker-compose.yml` to spin up MySQL, Ganache, and the FastAPI backend with one command.
- Add a GitHub Actions workflow that lints the Python code and runs `scripts/test_flow.py`.
- Add screenshots of the web frontend showing the manufacturer, distributor, pharmacy, and patient panels.
- Add a `CONTRIBUTING.md` with guidelines for smart contract changes and frontend development.
- Ensure `abi.json` and `.env` are listed in `.gitignore` so secrets and contract artifacts are never committed.
