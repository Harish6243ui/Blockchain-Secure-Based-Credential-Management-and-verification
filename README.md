# 🎓 VeriCert - Blockchain Certificate Verification Platform# VeriCert – Node.js Implementation



[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)A Node.js + Express service and static frontend for issuing, verifying, and managing university certificates with blockchain anchoring and W3C VC (JWT) support. Includes legacy certificate import, bulk issuance to ZIP, admin dashboard with alerts, and role-based authentication.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[![Blockchain](https://img.shields.io/badge/Blockchain-Ethereum-orange.svg)](https://ethereum.org/)## Features

[![W3C VC](https://img.shields.io/badge/W3C-Verifiable%20Credentials-purple.svg)](https://ww
w.w3.org/TR/vc-data-model/)- Issuance: Generate PDFs, compute content hashes, issue VC (JWT), and optionally anchor on-chain.

- Verification: Verify by hash or uploaded PDF; detect forged/mismatched credentials.

**VeriCert** is a comprehensive blockchain-powered certificate verification platform designed for educational institutions. Built for the **Smart India Hackathon 2025**, it provides secure certificate issuance, verification, and management with tamper-proof blockchain anchoring.- Legacy Import: CSV import for historical records with hashing and DID signature backfill.

- Bulk Issuance: Parse CSV/XLSX, issue many certificates, and download a ZIP of PDFs.

## 🚀 Features- Admin Dashboard: SSE alerts, stats, blacklist/unblacklist universities.

- Security: Per-university encrypted private keys (AES-256-GCM), JWT auth, password hashing.

### 🏛️ **Multi-Institutional Support**

- **University Dashboard**: Role-based access for certificate management## Tech Stack

- **Admin Portal**: System-wide administration and analytics- Backend: Node.js, Express, `ethers`, `did-jwt-vc`, `ed25519-did-provider`/`did-resolver`

- **Bulk Operations**: CSV/XLSX import for mass certificate issuance- Data: Postgres (NeonDB or any Postgres via `NEONDB_URL`)

- PDF & Assets: `pdf-lib`, `qrcode`, `archiver`, `multer`, `xlsx`, `csv-parse`

### 🔐 **Security & Authentication**- Frontend: Vanilla HTML/CSS/JS under `public/`

- **Blockchain Anchoring**: Ethereum-based certificate hash storage

- **W3C Verifiable Credentials**: Industry-standard JWT-based credentials## Project Structure

- **Encrypted Storage**: AES-256-GCM encryption for sensitive data```

- **DID Integration**: Decentralized Identity support with Ed25519node_implementation/

├─ server.js                 # Express server (ESM)

### 📄 **Certificate Management**├─ abi_vc.json               # Contract ABI (if used)

- **PDF Generation**: Dynamic certificate creation with QR codes├─ public/                   # Static frontend pages

- **Hash Verification**: SHA-256 content integrity validation│  ├─ index.html             # Optional landing/redirect

- **Legacy Support**: Import and verify pre-blockchain certificates│  ├─ login.html             # Unified login (admin/university)

- **OCR Integration**: Text extraction for enhanced verification│  ├─ university-dashboard.html

│  ├─ legacy.html            # Legacy import UI

### ⚡ **Advanced Capabilities**│  ├─ certificate-details.html

- **Real-time Alerts**: SSE-powered admin notifications│  ├─ verify.html

- **Batch Processing**: Background job queue for bulk operations│  └─ admin-dashboard.html   # Admin UI (if present)

- **University Blacklisting**: Administrative control over institutional access└─ README.md

- **API-First Design**: RESTful endpoints for integration```



## 🛠️ Technology Stack## Prerequisites

- Node.js 18+ (ESM, WebCrypto/crypto support, fetch)

### **Backend**- Postgres database (optional for limited functionality, required for most features)

- **Runtime**: Node.js 18+ (ESM)- RPC endpoint and wallet for blockchain features

- **Framework**: Express.js 5.x

- **Database**: PostgreSQL (NeonDB)## Environment Variables (.env)

- **Blockchain**: Ethers.js v6, Ethereum SepoliaCreate a `.env` file in this folder:

- **Authentication**: JWT, bcrypt```

PORT=3001

### **Blockchain & Identity**

- **Smart Contracts**: Solidity-based certificate storage# Blockchain

- **DID**: `did-jwt-vc`, `key-did-provider-ed25519`PROVIDER_URL=https://your-rpc.example

- **Cryptography**: Web Crypto API, SHA-256, Keccak256SERVER_WALLET_PRIVATE_KEY=0xYOUR_PRIVATE_KEY_HEX

CONTRACT_ADDRESS=0xYourContractAddress

### **Document Processing**

- **PDF**: pdf-lib, pdf-parse# Database (Postgres / NeonDB)

- **QR Codes**: qrcode libraryNEONDB_URL=postgres://user:pass@host:port/db?sslmode=require

- **Archives**: archiver (ZIP generation)NEONDB_SSL=true

- **Spreadsheets**: xlsx, csv-parse# Alternative: PGSSLMODE=require



### **Frontend**# Security

- **UI**: Vanilla HTML5/CSS3/JavaScriptKEY_ENCRYPTION_KEY=change-me-long-random-secret

- **Styling**: Modern CSS Grid/FlexboxJWT_SECRET=change-me-another-secret

- **UX**: Progressive enhancement, responsive design

# OCR (optional, for PDF text extraction assist if used)

## 📁 Project StructureOCRSPACE_API_KEY=

````

```Notes:

node_implementation/- `KEY_ENCRYPTION_KEY` is used to AES-GCM encrypt university private keys.

├── 📄 server.js                     # Main Express server (ESM)- `JWT_SECRET` is required for issuing/verifying auth tokens.

├── 📄 abi_vc.json                   # Smart contract ABI- If `NEONDB_URL` is not set, the app runs with limited functionality and warns on startup.

├── 📄 package.json                  # Dependencies & scripts

├── 📄 render.yaml                   # Deployment configuration## Install & Run

├── 📁 public/                       # Static frontend assetsWindows PowerShell commands:

│   ├── 🌐 index.html                # Landing page```powershell

│   ├── 🔐 login.html                # Unified authentication# From this directory

│   ├── 🏛️ university-dashboard.html  # Institution portalnpm install

│   ├── 👨‍💼 admin-register-university.html # Admin controls$env:PORT="3001"; node server.js

│   ├── 📄 certificate-details.html   # Certificate viewer```

│   ├── ✅ verify.html                # Verification interfaceThen open: `http://localhost:3001/`

│   ├── 📚 legacy.html               # Legacy import tools

│   └── 🔧 university-change-password.html## First Run

├── 📁 protected/                    # Secure file storage- The server auto-creates required tables on startup (when `NEONDB_URL` is set).

├── 📁 jobs/                         # Background job data- Admin seeding depends on your implementation; ensure you have at least one admin to register universities.

└── 📁 api-services/                 # Service modules

```## Frontend Pages

- `/login.html` – Unified login for admin/university roles

## 🚦 Quick Start- `/university-dashboard.html` – Issue certificate, bulk upload, wallet info

- `/legacy.html` – Import legacy certificates via CSV

### **Prerequisites**- `/certificate-details.html` – Render verified certificate details

- Node.js 18+ with ESM support- `/verify.html` – Upload/verify PDFs in-browser

- PostgreSQL database (NeonDB recommended)- `/admin` – Admin dashboard (stats, alerts)

- Ethereum wallet & RPC endpoint

- Modern web browser## Key Flows



### **Installation**### Authentication

- Endpoint: `POST /auth/login`

1. **Clone the repository**  - Body: `{ role: "admin"|"university", username/email, password }`

```bash  - Response: `{ token, role, ... }`

git clone https://github.com/ScarRanger/dot_envSIH2025.git- Send `Authorization: Bearer <token>` for protected endpoints.

cd actual_implementation/webapp/python/node_implementation- Convenience: For direct download links where headers aren’t sent by the browser, the server also accepts `?token=<JWT>` as a query parameter (e.g., bulk ZIP download).

```

### University First Login

2. **Install dependencies**- Newly registered universities are created with `force_password_change = TRUE`.

```bash- Frontend redirects to `/university-change-password.html` until changed.

npm install

```### Issuance

- Endpoint: `POST /issue` (auth, `multipart/form-data`)

3. **Environment setup**  - Accepts student/university fields and optionally `base_pdf`.

Create `.env` file:  - Returns issued certificate metadata and PDF buffers.

```env- A single issuance on the dashboard exposes a “Download PDF” button with the generated certificate.

# Server Configuration

PORT=3001### Verification

- Verify by hash: `GET /verify/:hash` (public)

# Database (Required for most features)- Verify by upload: `POST /verify` with `pdf_file` (public)

NEONDB_URL=postgres://user:pass@host:port/db?sslmode=require- The details page includes issuing university info and VC fields.

NEONDB_SSL=true

### Legacy Certificates

# Blockchain Configuration- CSV headers: `name,title,subject_id,issued_on`

PROVIDER_URL=https://sepolia.infura.io/v3/YOUR_KEY- Accepted `issued_on` formats: `YYYY-MM-DD` or `DD-MM-YYYY`/`DD/MM/YYYY`/`DD.MM.YYYY`

SERVER_WALLET_PRIVATE_KEY=0xYOUR_PRIVATE_KEY- Endpoints (auth):

CONTRACT_ADDRESS=0xYOUR_CONTRACT_ADDRESS  - `POST /legacy/preview` – Validate and preview rows

  - `POST /legacy/deploy` – Insert into `legacy_certificates`

# Security (REQUIRED)  - `POST /legacy/backfill` – Compute hashes, sign with DID for missing rows

KEY_ENCRYPTION_KEY=your-32-char-encryption-key-here  - Public verification: `GET /legacy/verify/:id` and `POST /legacy/manual-verify`

JWT_SECRET=your-jwt-secret-key-here

### Bulk Issuance

# Optional Services- Expected headers: `prn_number,name,title,subject_id`

OCRSPACE_API_KEY=your-ocr-api-key- Endpoints (auth):

```  - `POST /issue/bulk/preview` – Validate and preview sample

  - `POST /issue/bulk/start` – Queue job

4. **Start the server**  - `GET /issue/bulk/status/:jobId` – Poll status

```bash  - `GET /issue/bulk/download/:jobId?token=<JWT>` – Download ZIP when completed

npm start- The dashboard sets the download link with `?token=...` to support browsers that don’t send auth headers for anchor downloads.

# or

node server.js### Admin & Alerts

```- Admin dashboard: `/admin`

- Alerts SSE stream: `GET /api/alerts/stream`

5. **Access the application**- Stats: `GET /admin/stats`

Open your browser to `http://localhost:3001`- Alerts: `GET /admin/alerts`

- Universities:

## 🔧 Configuration  - `POST /admin/universities/register`

  - Blacklist: `POST /admin/universities/:id/blacklist` and `DELETE /admin/universities/:id/blacklist`

### **Database Schema**

The application auto-creates the following tables:## Database Schema (simplified)

- `universities` - Institution registration & credentials- `universities(id, name, email, password_hash, provider_url, contract_address, encrypted_private_key, public_address, force_password_change, created_at)`

- `certificates` - Modern certificate records- `certificates(id, name, title, student_id, subject_id, hash1, hash2, vc_jwt, university_id, tx_hash, created_at)`

- `legacy_certificates` - Pre-blockchain certificates- `legacy_certificates(id, name, title, subject_id, issued_on, university_id, legacy_hash, hash_algo, canonical_version, did_signature, signed_at, status, created_at)`

- `admins` - System administrators- `admins(id, username, password_hash, display_name, role, created_at, active)`

- `alerts` - System notifications- `alerts(id, type, details, created_at)`

- `university_blacklist` - Access control- `university_blacklist(id, uni_id, reason, blacklisted_at)`



### **Blockchain Setup**## Troubleshooting

1. Deploy the certificate storage smart contract- Server exits with code 1 on startup:

2. Configure `CONTRACT_ADDRESS` and `PROVIDER_URL`  - Ensure `.env` is present and the required vars are set (`JWT_SECRET`, `KEY_ENCRYPTION_KEY`, database vars if using DB).

3. Fund the server wallet for gas fees  - Check RPC/contract env for blockchain setup if enabled.

4. Set university-specific wallet configurations- Database not connected:

  - The server logs a warning if `NEONDB_URL` is missing. Most features require it.

## 📖 API Documentation- Bulk ZIP download shows `missing_authorization_header`:

  - Use the provided download link that includes `?token=<JWT>` or pass `Authorization` header via XHR/fetch.

### **Authentication**- Legacy CSV date parsing fails:

```http  - Ensure `issued_on` uses `YYYY-MM-DD` or day-first formats listed above.

POST /auth/login

Content-Type: application/json## Development Tips

- Use a separate test Postgres DB and RPC endpoint.

{- Consider `nodemon` for live-reload during development.

  "role": "university|admin",- Keep your `.env` out of version control.

  "email": "user@example.com",

  "password": "password"---

}If you need help wiring up additional pages, integrating branding (favicon/logo), or addressing a specific runtime error, open an issue or ping the maintainers.

```

### **Certificate Issuance**
```http
POST /issue
Authorization: Bearer <token>
Content-Type: multipart/form-data

Fields: name, title, student_id, subject_id, base_pdf (optional)
```

### **Verification**
```http
POST /verify
Content-Type: multipart/form-data

Fields: pdf_file
```

### **Legacy Import**
```http
POST /legacy/preview
Authorization: Bearer <token>
Content-Type: multipart/form-data

Fields: csv_file (columns: name, title, subject_id, issued_on)
```

### **Bulk Operations**
```http
POST /issue/bulk/start
Authorization: Bearer <token>
Content-Type: multipart/form-data

Fields: csv_file (columns: prn_number, name, title, subject_id)
```

## 🎯 Usage Scenarios

### **For Universities**
1. **Register** with system admin
2. **Login** to university dashboard
3. **Issue individual certificates** or **bulk import** from CSV/XLSX
4. **Download certificates** as PDFs with QR codes
5. **Monitor** issuance statistics and blockchain transactions

### **For Students/Public**
1. **Upload certificate PDF** on verification page
2. **View detailed verification** results with blockchain proof
3. **Check hash integrity** and issuing institution validity
4. **Access legacy certificates** via manual verification form

### **For Administrators**
1. **Register new universities** in the system
2. **Monitor system alerts** and usage statistics
3. **Blacklist/whitelist institutions** as needed
4. **Manage** system-wide configuration and security

## 🔒 Security Features

### **Data Protection**
- **Encrypted Private Keys**: University wallets secured with AES-256-GCM
- **Password Hashing**: bcrypt with salt rounds
- **JWT Authentication**: Secure token-based auth with configurable expiry
- **HTTPS Ready**: Helmet.js security headers included

### **Blockchain Security**
- **Hash Anchoring**: Certificate content hashes stored on-chain
- **Immutable Records**: Blockchain provides tamper-proof audit trail
- **Gas Optimization**: Efficient contract interactions
- **Multi-signature Support**: Ready for enhanced wallet security

### **Input Validation**
- **File Type Validation**: PDF-only uploads with MIME type checking
- **Size Limits**: Configurable file size restrictions
- **SQL Injection Protection**: Parameterized queries throughout
- **XSS Prevention**: Input sanitization and CSP headers

## 🚀 Deployment

### **Render.com (Recommended)**
```yaml
# render.yaml
services:
  - type: web
    name: vericert
    env: node
    plan: starter
    buildCommand: npm install
    startCommand: npm start
    envVars:
      - key: NODE_ENV
        value: production
```

### **Docker**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3001
CMD ["npm", "start"]
```

### **Environment Variables for Production**
- Set strong `JWT_SECRET` and `KEY_ENCRYPTION_KEY`
- Use managed PostgreSQL service (NeonDB, AWS RDS, etc.)
- Configure proper CORS origins
- Enable SSL/TLS termination
- Set up monitoring and logging

## 🤝 Contributing

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### **Development Guidelines**
- Follow ESM module standards
- Write comprehensive tests for new features
- Update documentation for API changes
- Ensure blockchain integration testing
- Maintain security best practices

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🏆 Acknowledgments

- **Smart India Hackathon 2025** - Platform for innovation
- **W3C Verifiable Credentials** - Standards compliance
- **Ethereum Foundation** - Blockchain infrastructure
- **Open Source Community** - Dependencies and tools

## 📞 Support

For support and questions:
- 📧 **Email**: [Your support email]
- 💬 **Issues**: [GitHub Issues](https://github.com/ScarRanger/dot_envSIH2025/issues)
- 📖 **Documentation**: [Project Wiki](https://github.com/ScarRanger/dot_envSIH2025/wiki)

---

**Built with ❤️ for Smart India Hackathon 2025** | **Securing Education Through Blockchain Innovation**