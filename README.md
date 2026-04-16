# 🛡️ Novashield Offer & MSA System

A comprehensive web application for generating, sending, and collecting digital acceptance of **internship offer letters** and **Master Service Agreements (MSAs)** for Novashield Cybertech LLP.

---

## Features

### Offer Letters
- **Admin Form** — Fill in intern details with live real-time preview
- **Email Delivery** — Sends branded emails via SMTP (Titan Email)
- **Digital Signature** — Intern types their name to sign and accept
- **Auto Date** — Acceptance date recorded automatically
- **Admin Notification** — Instant email when intern accepts
- **PDF Generation** — Both unsigned and signed copies

### MSA (Master Service Agreements)
- **Client Agreement Form** — Create MSAs for business clients
- **Service Details** — Track services, terms, and payment conditions
- **Client Signature** — Digital signing with role designation
- **Dual Confirmation** — Both parties receive signed copies

### General
- **SQLite Storage** — Local database, no cloud required
- **PDF Attachments** — All documents sent as PDF attachments
- **Status Tracking** — Monitor pending, accepted offers/MSAs

---

## Quick Start

### 1. Prerequisites
- Node.js v18 or later
- npm

### 2. Install Dependencies

```bash
cd novashield-offer-system
npm install
```

### 3. Configure Environment

```bash
cp .env.example .env
```

Open `.env` and fill in:

| Variable     | Description                                            |
|-------------|--------------------------------------------------------|
| `PORT`       | Port to run the server (default: `3000`)              |
| `BASE_URL`   | Public URL (e.g. `https://hiring.novashield.in`)      |
| `EMAIL_USER` | Your Titan email                                      |
| `EMAIL_PASS` | Your Titan email password                             |
| `SMTP_HOST`  | `smtp.titan.email` (default)                          |
| `SMTP_PORT`  | `465` (SSL) or `587` (STARTTLS)                       |

### 4. Run

```bash
# Production
npm start

# Development (auto-restart on changes)
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000)

---

## How It Works

### Offer Letter Flow
```
Admin fills form
      ↓
Clicks "Send Offer Letter"
      ↓
Server saves to SQLite + sends email to intern
      ↓
Intern receives email → clicks link
      ↓
Intern sees formatted offer letter
      ↓
Intern types name in Signature field → clicks Accept
      ↓
Server records acceptance with today's date
      ↓
Admin receives notification email with full details
```

### MSA Flow
```
Admin fills client details
      ↓
Clicks "Send MSA"
      ↓
Server saves + sends agreement to client
      ↓
Client clicks link → reviews MSA
      ↓
Client adds signature + role → submits
      ↓
Both parties receive signed PDF copy
```

---

## API Endpoints

### Offers
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/offers` | Create and send offer |
| GET | `/api/offers/:id` | Get offer details |
| POST | `/api/offers/:id/accept` | Accept offer |
| GET | `/offer/:id` | View acceptance page |

### MSA
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/msa` | Create and send MSA |
| GET | `/api/msa/:id` | Get MSA details |
| POST | `/api/msa/:id/accept` | Accept MSA |
| GET | `/msa/:id` | View MSA page |

---

## Deployment (Optional)

1. Set `BASE_URL` in `.env` to your domain
2. Use PM2 for process management:
   ```bash
   npm install -g pm2
   pm2 start server.js --name novashield
   pm2 save
   ```
3. Set up Nginx reverse proxy
4. Add SSL with Let's Encrypt

---

## File Structure

```
novashield-offer-system/
├── server.js          ← Express server + email logic
├── db.js              ← SQLite database layer
├── pdf.js             ← PDF generation (Puppeteer)
├── package.json
├── .env.example       ← Environment template
├── offers.db          ← Auto-created SQLite DB
└── public/
    ├── index.html     ← Admin dashboard
    ├── offer.html    ← Offer acceptance page
    └── msa.html      ← MSA acceptance page
```

---

## Titan SMTP Settings

| Setting   | Value              |
|-----------|--------------------|
| Host      | `smtp.titan.email` |
| Port      | `587`              |
| Security  | STARTTLS           |
| Username  | Your full email    |
| Password  | Your email password|

---

*Built for Novashield Cybertech LLP — novashield.in*
