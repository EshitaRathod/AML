# AML Shield — Anti-Money Laundering Monitoring System

A production-ready AML compliance platform with real-time alert monitoring, rules engine, and case management.

## Project Structure

```
aml-complete/
├── backend/          # Node.js + Express API
│   ├── server.js     # HTTP + Socket.IO server
│   ├── src/
│   │   ├── app.js             # Express app setup
│   │   ├── config/database.js # PostgreSQL connection
│   │   ├── middleware/auth.js  # JWT authentication
│   │   ├── routes/            # REST API routes
│   │   ├── rules-engine/      # AML detection rules
│   │   ├── ingestion/         # File upload + processing
│   │   └── services/          # Socket.IO service
│   └── .env.example
├── frontend/         # React + Tailwind UI
│   └── src/
│       ├── pages/    # Dashboard, Alerts, Transactions, Cases, Customers, Rules
│       ├── components/ui/  # Shared UI components
│       ├── services/api.js # Axios API client
│       └── hooks/          # useAuth, useSocket
└── database/
    └── schema.sql    # Full PostgreSQL schema + seed data
```

## Quick Start

### 1. Database Setup
```bash
# Create PostgreSQL database
createdb aml_db

# Run schema + seed data
psql -d aml_db -f database/schema.sql
```

### 2. Backend
```bash
cd backend
cp .env.example .env
# Edit .env with your DB credentials

npm install
npm run dev    # Development with nodemon
# OR
npm start      # Production
```

### 3. Frontend
```bash
cd frontend
npm install
npm start      # Starts on http://localhost:3000
```

## Demo Credentials
| Role               | Email                | Password   |
|--------------------|----------------------|------------|
| Compliance Officer | sarah@amlbank.com    | Admin@123  |
| Analyst            | rahul@amlbank.com    | Admin@123  |
| Admin              | admin@amlbank.com    | Admin@123  |

> Note: The password hash in schema.sql is for `Admin@123` using bcrypt.
> For production, regenerate with: `bcrypt.hashSync('YourPassword', 10)`

## API Endpoints

| Method | Endpoint                      | Description              |
|--------|-------------------------------|--------------------------|
| POST   | /api/auth/login               | Authenticate user        |
| GET    | /api/dashboard/stats          | Dashboard statistics      |
| GET    | /api/transactions             | List transactions         |
| GET    | /api/alerts                   | List alerts (filterable)  |
| PATCH  | /api/alerts/:id               | Update alert status/notes |
| GET    | /api/cases                    | List cases                |
| POST   | /api/cases                    | Create investigation case |
| GET    | /api/customers                | List customers            |
| GET    | /api/rules                    | List AML rules            |
| PATCH  | /api/rules/:id                | Toggle/update rule        |
| POST   | /api/upload/transactions      | Upload CSV/Excel file     |

## AML Rules
| Code | Name                   | Description                                    |
|------|------------------------|------------------------------------------------|
| R001 | High Amount Transfer   | Single txn > ₹10,00,000                       |
| R002 | Rapid Frequency        | 5+ txns within 30 minutes                     |
| R003 | Dormant Account        | 180+ days inactive then large txn             |
| R004 | Mule Account Pattern   | Many small credits → single large debit       |
| R005 | Structuring/Smurfing   | Multiple txns just below threshold in 24h      |

## Frontend — Demo Mode
The frontend works **without a backend** using built-in mock data.
When the backend is running, it automatically switches to live API data.
