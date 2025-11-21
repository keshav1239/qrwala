# qrwala

# 📦 QR Review Generator Platform

**Scan → Select Sentiment → Auto-Generated Review → Copy → Paste on Google/Other Sites**
A frictionless review booster system for businesses, with analytics and QR-code management for sales teams.

## 🚀 Overview

This project is a **QR-based review generation and analytics system**.

### What it does

* Businesses get **unique QR codes** for different review platforms (Google, Facebook, Practo, etc.)
* Customers scan the QR → choose **Positive/Negative** → get an **auto-generated review** they can copy/paste.
* Salesperson/business dashboard shows:
  ✓ Total scans
  ✓ Copies
  ✓ Redirects to Google review page
  ✓ Conversion rates
  ✓ Business & QR management

### Why this exists

Getting customers to leave reviews is hard. Typing long reviews on mobile is harder.
This system removes friction and increases conversion with auto-generated review drafts and simple flows.

---

# 🧩 Core Features

## 🔍 Customer (Scanner) Experience

* Mobile-first landing page
* Positive / Negative selection
* Auto-populated review text (short/medium/long)
* One-tap **Copy Review**
* One-tap redirect to Google/Facebook/other review pages
* No login required

## 💼 Sales / Business Dashboard

* Create & manage businesses
* Add review destinations
* Generate QR codes (PNG / SVG / PDF)
* View analytics (scans, copies, opens, conversion rate)
* Export CSV reports
* Templates for review sentences

## 📊 Admin (Platform Owner)

* Manage users (salespeople/business owners)
* Supervise analytics & usage
* Manage subscriptions (future)

---

# 🏗️ Architecture

## High-Level Design

```
Customer Scan → Short-link Redirect → Landing Page
                           ↓
                        Backend API
                           ↓
                Review Templates + Events
                           ↓
                 Analytics Dashboard (Admin)
```

### Components

* **Frontend (Next.js/React)**

  * Public landing pages
  * Business + Admin dashboards
* **Backend (Spring Boot)**

  * Auth
  * Business CRUD
  * QR code generation
  * Template engine
  * Analytics aggregation
* **DB (PostgreSQL)**

  * Normalized relational schema
* **Short-Link Router**

  * Fast redirect + event logging
* **S3 Storage**

  * QR artifacts (SVG/PNG/PDF)
* **CDN (CloudFront)**

  * Caching static assets

---

# 🗄️ Database Schema Overview

### **Business**

* id
* name
* address
* google_place_id

### **Review Destinations**

* business_id
* provider (GOOGLE, FACEBOOK, etc.)
* target_url

### **QR Codes**

* code (short unique string)
* business_id
* destination_id
* template_id
* s3_url (generated PNG/SVG/PDF)

### **Templates**

* sentiment (POSITIVE/NEGATIVE)
* language
* body

### **Events**

* event_type (SCAN, COPY, OPEN_TARGET, POST_CONFIRMED)
* metadata json
* ip + user_agent

### **Analytics (materialized)**

* scans
* copies
* opens
* conversion rate

---

# ⚙️ Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring Security (JWT)
* PostgreSQL
* Flyway Migrations
* Swagger / OpenAPI
* ZXing (QR generation)
* AWS SDK (S3 upload)

### Frontend

* React / Next.js
* Tailwind CSS
* TanStack Query
* ShadCN Components

### Infrastructure

* Docker & Docker Compose
* NGINX (reverse proxy)
* AWS S3 + CloudFront
* GitHub Actions (CI/CD)

---

# 🛠️ Local Development Setup

## 1. Clone Repo

```bash
git clone https://github.com/<yourusername>/qr-review-generator.git
cd qr-review-generator
```

## 2. Install Dependencies

### Backend

```
cd backend
./mvnw install
```

### Frontend

```
cd frontend
npm install
```

## 3. Environment Variables

Create `.env` files.

### Backend `.env`

```
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/qrgenerator
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=postgres
JWT_SECRET=change-me
AWS_BUCKET_NAME=your-bucket
AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
BASE_SHORT_URL=https://r.yourdomain.com/c/
```

### Frontend `.env.local`

```
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080/api
```

## 4. Start Local Infra (DB)

```
docker compose up -d
```

## 5. Run Backend

```
cd backend
./mvnw spring-boot:run
```

## 6. Run Frontend

```
cd frontend
npm run dev
```

---

# 🧪 Testing

## Backend Tests

```
./mvnw test
```

## Frontend Tests

```
npm test
```

---

# 🌀 API Documentation

After starting backend, open:

```
http://localhost:8080/swagger-ui.html
```

Includes:

* Auth
* Business CRUD
* Destinations
* Templates
* QR Generation
* Event Logging
* Analytics

---

# 🔐 Security

### Implemented

* JWT authentication
* Role-based access
* Rate limiting (API & short-link)
* Sanitization of URLs
* No auto-posting to Google (TOS compliant)
* IP logging + fraud detection basics

### Planned

* 2FA for admin
* Device fingerprinting for analytics accuracy

---

# 🧱 Folder Structure

```
/backend
  /src/main/java/... (Spring Boot)
  /src/main/resources/db/migration (Flyway)
  pom.xml

/frontend
  /app
  /components
  /lib
  package.json

/infra
  docker-compose.yml
  nginx.conf

README.md
```

---

# 🧬 Review Template Engine

Templates support Mustache-style placeholders:

```
"Visited {{business_name}}. Staff was {{adjective}} and experience was {{sentiment_phrase}}."
```

Supported placeholders:

* business_name
* service
* doctor
* sentiment_adjective
* date

---

# 🧮 Analytics

Tracked events:

| Event          | Meaning                     |
| -------------- | --------------------------- |
| SCAN           | QR scanned                  |
| COPY           | Review copied               |
| OPEN_TARGET    | User opened review link     |
| POST_CONFIRMED | User self-confirmed posting |

Daily aggregation job materializes analytics for dashboard.

---

# 📈 Roadmap

### Phase 1 — MVP

* Business onboarding
* QR generation (PNG/SVG/PDF)
* Positive/Negative templates
* Event logging
* Dashboard analytics

### Phase 2 — Enhancements

* Multi-language (Hindi, Hinglish, English)
* A/B testing templates
* Short-link auto-redirect deeper into Google Maps app
* Print templates with bleed

### Phase 3 — Commercialization

* Billing & subscriptions
* Team management
* White-label branding
* API for partners

---

# 🤝 Contributing

PRs welcome!
Please create an issue before adding/deleting features.

---

# 📝 License

Licensed under **MIT License**.

---
