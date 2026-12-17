# Internship Records REST API

A beginner-friendly REST API for creating and managing internship listings. It uses Express.js for HTTP endpoints and SQLite for persistent storage. The database and fictional starter records are created automatically when the server starts.

## Objectives

- Perform CRUD operations on internship records.
- Validate required fields and user-provided values.
- Search by company name and paginate list results.
- Persist records across server restarts with SQLite.
- Provide consistent JSON responses and useful HTTP status codes.

## Technologies

- Node.js 22 or later
- Express.js
- SQLite powered by `better-sqlite3`
- dotenv
- Postman (for manual API testing)

## Project structure

```text
internship-api/
├── database/
│   ├── schema.sql                 # Creates the internships table
│   └── seed.sql                   # Inserts 10 idempotent sample records
├── src/
│   ├── config/
│   │   └── database.js            # Opens SQLite and runs schema and seed SQL
│   ├── controllers/
│   │   └── internshipController.js# Database operations and response handling
│   ├── middleware/
│   │   └── errorHandler.js        # Centralized error responses
│   ├── routes/
│   │   └── internshipRoutes.js    # Maps HTTP routes to controllers
│   ├── validators/
│   │   └── internshipValidator.js # Request body validation
│   └── app.js                     # Express application configuration
├── .env                           # Local port and database path (not committed)
├── .env.example                   # Safe environment-variable template
├── .gitignore
├── package.json
└── server.js                      # Starts the HTTP server
```

## Installation and run

Open a terminal in the `internship-api` folder and run:

```bash
npm install
npm start
```

The API listens at `http://localhost:3000`. For development with Node's file watcher, use `npm run dev`.

The checked-in local `.env` contains only non-secret defaults and is excluded from Git. To set up another machine, copy `.env.example` to `.env` and adjust values if needed:

```env
PORT=3000
DB_PATH=./database/internships.sqlite
```

`DB_PATH` may be absolute or relative to the project folder. On startup, the application creates the database directory if required, runs `database/schema.sql`, then executes `database/seed.sql`. Seed rows are inserted only when that company-and-role pair is not already present, so restarting the server or rerunning the seed SQL does not duplicate those sample records. Your SQLite database file is kept locally and ignored by Git.

## Data model

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | Integer | Yes | Auto-incrementing primary key |
| `company_name` | String | Yes | Must not be empty |
| `role` | String | Yes | Must not be empty |
| `location` | String | Yes | Must not be empty |
| `internship_type` | String | Yes | `Remote`, `On-site`, or `Hybrid` |
| `stipend` | Number | No | Must be non-negative when provided |
| `duration` | String | Yes | Must not be empty |
| `description` | String | No | Optional |
| `application_link` | URL | No | Optional; must use `http` or `https` |
| `created_at` | Date/time | Yes | Set by SQLite |
| `updated_at` | Date/time | Yes | Set by SQLite and refreshed on update |

## API endpoints

Base URL: `http://localhost:3000`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/internships` | List internships; supports pagination and company search |
| `GET` | `/api/internships/:id` | Get one internship |
| `POST` | `/api/internships` | Create an internship |
| `PUT` | `/api/internships/:id` | Replace an internship's editable fields |
| `DELETE` | `/api/internships/:id` | Delete an internship |

### List, search, and pagination

```http
GET /api/internships?page=1&limit=5&search=Northstar
```

All query parameters are optional. Defaults are `page=1` and `limit=10`; page and limit must be positive integers. `search` matches part of the company name. A successful response includes:

```json
{
  "success": true,
  "message": "Internships retrieved successfully",
  "data": {
    "internships": [],
    "pagination": {
      "currentPage": 1,
      "recordsPerPage": 5,
      "totalRecords": 10,
      "totalPages": 2
    }
  }
}
```

### Get one

```http
GET /api/internships/1
```

### Create

Send JSON with `Content-Type: application/json`:

```http
POST /api/internships
```

```json
{
  "company_name": "ABC Technologies",
  "role": "Java Developer",
  "location": "Chennai",
  "internship_type": "Hybrid",
  "stipend": 10000,
  "duration": "3 Months",
  "description": "Work with the backend engineering team.",
  "application_link": "https://example.com/jobs/java-intern"
}
```

A successful creation responds with HTTP `201`:

```json
{
  "success": true,
  "message": "Internship created successfully",
  "data": {
    "id": 11,
    "company_name": "ABC Technologies",
    "role": "Java Developer",
    "location": "Chennai",
    "internship_type": "Hybrid",
    "stipend": 10000,
    "duration": "3 Months",
    "description": "Work with the backend engineering team.",
    "application_link": "https://example.com/jobs/java-intern",
    "created_at": "2026-01-01 10:00:00",
    "updated_at": "2026-01-01 10:00:00"
  }
}
```

`stipend`, `description`, and `application_link` are optional; an omitted stipend is stored as `null`.

### Update

`PUT` replaces all required editable fields, so provide the same required values as for create:

```http
PUT /api/internships/11
```

```json
{
  "company_name": "ABC Technologies",
  "role": "Senior Java Developer Intern",
  "location": "Chennai",
  "internship_type": "On-site",
  "stipend": 12000,
  "duration": "4 Months",
  "description": "Updated internship details.",
  "application_link": "https://example.com/jobs/java-intern"
}
```

### Delete

```http
DELETE /api/internships/11
```

## Responses and validation

Successful requests use `success: true`, a `message`, and `data`. Errors use `success: false` and a readable message. Validation failures also include an `errors` array:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    "Company name is required and cannot be empty.",
    "Internship type must be Remote, On-site, or Hybrid."
  ]
}
```

The API uses `200` for successful reads, updates, and deletes; `201` for creation; `400` for invalid input; `404` for missing resources or routes; and `500` for unexpected server errors. Invalid IDs and pagination values receive `400`.

## Test with Postman

1. Start the server with `npm start`.
2. Create a Postman collection and set its base URL to `http://localhost:3000`.
3. Add requests for:
   - **GET all:** `GET {{baseUrl}}/api/internships`
   - **GET by ID:** `GET {{baseUrl}}/api/internships/1`
   - **POST:** `POST {{baseUrl}}/api/internships`; select **Body → raw → JSON** and use the create example above.
   - **PUT:** `PUT {{baseUrl}}/api/internships/11`; use the update example (replace `11` with the returned ID).
   - **DELETE:** `DELETE {{baseUrl}}/api/internships/11`
   - **Pagination:** `GET {{baseUrl}}/api/internships?page=1&limit=5`
   - **Company search:** `GET {{baseUrl}}/api/internships?search=Northstar`
   - **Invalid input:** `POST {{baseUrl}}/api/internships` with an empty company name, unsupported internship type, negative stipend, or malformed URL and confirm the `400` response.
4. For `POST` and `PUT`, set `Content-Type: application/json`.
5. To verify persistence, create a record, restart the server, and fetch it by ID.

You can optionally add `baseUrl` as a Postman environment variable with value `http://localhost:3000`.

## Screenshots

Add Postman request/response screenshots here when available.

## GitHub preparation

Commit the source code, SQL files, and README. `.gitignore` excludes `node_modules`, the local `.env`, SQLite database files, and common local artifacts. Share `.env.example` for configuration setup; do not commit personal secrets.
