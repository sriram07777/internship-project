# Internship REST API

A beginner-friendly, production-structured **Internship REST API with Persistent SQLite Database Storage** built using **Node.js**, **Express.js**, and **SQLite** (via Node.js built-in `node:sqlite`).

## Project Description

This backend REST API powers an Internship Board application. It provides full CRUD (Create, Read, Update, Delete) operations, pagination, search, multi-field filtering, strict input validation, centralized error handling, and persistent relational storage in SQLite. On first startup, the server automatically creates the database, builds the `internships` table, and seeds 12 sample internship records without duplicating rows across server restarts.

## Technologies Used

- **Node.js** (`>= 22.5.0`, tested on `v24.20.0`)
- **Express.js** (`^4.21.2`)
- **SQLite** (via Node.js built-in `node:sqlite` `DatabaseSync`)
- **dotenv** (`^16.4.7`) — environment variable configuration
- **cors** (`^2.8.5`) — Cross-Origin Resource Sharing
- **nodemon** (`^3.1.9`) — automatic server reload in development
- **Node.js Test Runner (`node --test`)** — automated API & persistence testing

## Features

- Full RESTful CRUD endpoints (`/api/internships` and `/api/internships/:id`)
- Automatic SQLite database initialization and one-time seed data import
- Pagination (`page`, `limit`), keyword search (`search`), and filtering (`location`, `mode`, `status`)
- Comprehensive input validation with clear, structured error arrays
- Consistent JSON response envelopes (`200`, `201`, `400`, `404`, `500`)
- Parameterized SQL queries (`?` placeholders) to prevent SQL injection
- Centralized error handling and 404 route middleware
- Graceful server shutdown (`SIGINT` / `SIGTERM`) closing the SQLite connection cleanly

## Folder Structure

```text
internship-rest-api/
│
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   └── internshipController.js
│   ├── routes/
│   │   └── internshipRoutes.js
│   ├── middleware/
│   │   ├── errorMiddleware.js
│   │   └── notFoundMiddleware.js
│   ├── validators/
│   │   └── internshipValidator.js
│   ├── app.js
│   └── server.js
│
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── internships.db
│
├── examples/
│   └── api-examples.json
│
├── tests/
│   └── internship.test.js
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Installation Instructions

1. Open a terminal and navigate into the project directory:

   ```bash
   cd D:\internship\internship-rest-api
   ```

2. Install all Node.js dependencies:

   ```bash
   npm install
   ```

3. Create your local environment file from `.env.example` (optional — sensible defaults are built in):

   ```bash
   copy .env.example .env
   ```

## How to Run the Project

### Start in Production / Standard Mode

```bash
npm start
```

### Start in Development Mode (with `nodemon`)

```bash
npm run dev
```

By default, the server starts at `http://localhost:5000`.

## Database Schema

Table: `internships` (defined in `database/schema.sql`)

| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Unique internship ID |
| `title` | `TEXT` | `NOT NULL` | Internship role title |
| `company` | `TEXT` | `NOT NULL` | Company name |
| `location` | `TEXT` | `NOT NULL` | City / country or Remote |
| `mode` | `TEXT` | `NOT NULL`, `IN ('Remote', 'Hybrid', 'On-site')` | Work mode |
| `type` | `TEXT` | `NOT NULL`, `IN ('Full-time', 'Part-time')` | Internship schedule type |
| `stipend` | `REAL` | `NOT NULL`, `CHECK (stipend >= 0)` | Monthly stipend |
| `duration` | `TEXT` | `NOT NULL` | Duration (e.g., `6 Months`) |
| `description` | `TEXT` | `NOT NULL` | Role description |
| `skills` | `TEXT` | `NOT NULL DEFAULT ''` | Required skills |
| `apply_url` | `TEXT` | `DEFAULT ''` | Application URL (optional) |
| `status` | `TEXT` | `NOT NULL DEFAULT 'Active'`, `IN ('Active', 'Closed')` | Listing status |
| `created_at` | `TEXT` | `NOT NULL DEFAULT (datetime('now'))` | Creation timestamp (UTC) |
| `updated_at` | `TEXT` | `NOT NULL DEFAULT (datetime('now'))` | Last updated timestamp (UTC) |

## API Endpoint Documentation

Base URL: `http://localhost:5000`

| Method | Endpoint | Description | Success Code |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | API status and available endpoints | `200` |
| `GET` | `/api/internships` | List internships (supports pagination, search, filters) | `200` |
| `GET` | `/api/internships/:id` | Get a single internship by ID | `200` |
| `POST` | `/api/internships` | Create a new internship | `201` |
| `PUT` | `/api/internships/:id` | Update an existing internship by ID | `200` |
| `DELETE` | `/api/internships/:id` | Delete an internship by ID | `200` |

### Query Parameters for `GET /api/internships`

- `page` — Page number (default: `1`)
- `limit` — Records per page, `1–100` (default: `10`)
- `search` — Search across `title`, `company`, `description`, `skills`, and `location`
- `location` — Filter by location (case-insensitive partial match)
- `mode` — Filter by `Remote`, `Hybrid`, or `On-site`
- `status` — Filter by `Active` or `Closed`

Example:

```bash
curl "http://localhost:5000/api/internships?page=1&limit=5&mode=Hybrid&status=Active"
```

## Request Body Examples

See `examples/api-examples.json` for ready-to-import Postman / Thunder Client payloads.

### `POST /api/internships`

```json
{
  "title": "Express & SQLite Backend Intern",
  "company": "HarborStack Labs",
  "location": "Bengaluru, India",
  "mode": "Remote",
  "type": "Full-time",
  "stipend": 18000,
  "duration": "4 Months",
  "description": "Design REST endpoints, write input validators, and maintain SQLite persistence.",
  "skills": "Node.js, Express.js, SQLite, REST APIs",
  "apply_url": "https://harborstack.example.com/apply/backend-intern",
  "status": "Active"
}
```

### `PUT /api/internships/1`

```json
{
  "title": "Senior Backend Node.js Intern",
  "company": "CloudHarbor Tech",
  "location": "Bengaluru, India",
  "mode": "Hybrid",
  "type": "Full-time",
  "stipend": 23000,
  "duration": "6 Months",
  "description": "Build and test scalable Express REST APIs backed by SQLite.",
  "skills": "Node.js, Express.js, SQLite, Integration Testing",
  "apply_url": "https://careers.cloudharbor.example.com/internships/nodejs-backend",
  "status": "Active"
}
```

## Response Examples

### List Response (`200 OK`)

```json
{
  "success": true,
  "message": "Internships fetched successfully",
  "data": [
    {
      "id": 12,
      "title": "Database Administration Intern",
      "company": "CoreBridge Technologies",
      "location": "Chennai, India",
      "mode": "On-site",
      "type": "Full-time",
      "stipend": 19000,
      "duration": "5 Months",
      "description": "Support schema migrations, query optimization, and automated database backup verification.",
      "skills": "SQLite, PostgreSQL, SQL, Data Modeling",
      "apply_url": "https://corebridge.example.com/careers/dba-intern",
      "status": "Closed",
      "created_at": "2026-12-13 03:20:00",
      "updated_at": "2026-12-13 03:20:00"
    }
  ],
  "pagination": {
    "totalRecords": 12,
    "currentPage": 1,
    "totalPages": 2,
    "limit": 10
  }
}
```

### Single Item Response (`200 OK` / `201 Created`)

```json
{
  "success": true,
  "message": "Internship fetched successfully",
  "data": {
    "id": 1,
    "title": "Backend Node.js Developer Intern",
    "company": "CloudHarbor Tech",
    "location": "Bengaluru, India",
    "mode": "Hybrid",
    "type": "Full-time",
    "stipend": 20000,
    "duration": "6 Months",
    "description": "Build RESTful APIs using Node.js, Express.js, and SQLite while writing clean unit and integration tests.",
    "skills": "Node.js, Express.js, SQLite, REST APIs",
    "apply_url": "https://careers.cloudharbor.example.com/internships/nodejs-backend",
    "status": "Active",
    "created_at": "2026-12-13 03:20:00",
    "updated_at": "2026-12-13 03:20:00"
  }
}
```

### Validation Error Response (`400 Bad Request`)

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    "Company is required.",
    "Stipend must be a non-negative number."
  ]
}
```

## Testing Instructions

### Automated Integration Tests

Run the built-in Node.js test suite (tests all 5 endpoints, pagination, search, filtering, input validation, error handling, and SQLite persistence across server restart):

```bash
npm test
```

### Manual Testing with cURL, Postman, or Thunder Client

1. Start the server (`npm run dev`).
2. Test fetching all internships:

   ```bash
   curl http://localhost:5000/api/internships
   ```

3. Test creating a new internship:

   ```bash
   curl -X POST http://localhost:5000/api/internships \
     -H "Content-Type: application/json" \
     -d "{\"title\":\"API Intern\",\"company\":\"DemoTech\",\"location\":\"Remote\",\"mode\":\"Remote\",\"type\":\"Full-time\",\"stipend\":15000,\"duration\":\"3 Months\",\"description\":\"Build Express endpoints\",\"skills\":\"Node.js, SQLite\",\"status\":\"Active\"}"
   ```

## Example Screenshots

When submitting or showcasing this project, capture screenshots of your API client (Postman or Thunder Client) showing:
1. `GET /api/internships` returning `200 OK` with `pagination`
2. `POST /api/internships` returning `201 Created`
3. `PUT /api/internships/:id` returning `200 OK`
4. `DELETE /api/internships/:id` returning `200 OK`
5. `400 Validation failed` and `404 Not Found` error responses
