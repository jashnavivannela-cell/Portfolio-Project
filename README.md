# Personal Portfolio Website

A responsive, full-stack portfolio website built with HTML, CSS, JavaScript, Node.js, Express and MongoDB. It includes a polished portfolio interface and a working contact form that stores messages in MongoDB.

## Features

- Responsive layout for desktop, tablet and mobile
- About, skills, projects and contact sections
- Mobile navigation menu and interactive contact form
- REST API endpoint for saving contact messages
- MongoDB persistence with Mongoose timestamps
- Server-side validation and clear API responses
- Helmet security headers and rate limiting on the contact endpoint
- Automated API validation tests

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Testing | Node.js Test Runner, Supertest |

## Requirements

- Node.js 18 or later
- npm
- MongoDB Community Server or a MongoDB Atlas database

## Setup and run

1. Extract the ZIP and open the project folder in VS Code.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root by copying `.env.example`.
4. Set `MONGODB_URI` in `.env`. For a local MongoDB installation, use:

   ```env
   MONGODB_URI=mongodb://127.0.0.1:27017/portfolio_db
   PORT=5000
   NODE_ENV=development
   ```

   For MongoDB Atlas, paste your database connection string as the value of `MONGODB_URI`. Keep credentials private and never commit `.env`.

5. Make sure MongoDB is running, then start the server:

   ```bash
   npm start
   ```

6. Open `http://localhost:5000` in your browser.

For automatic server restart during development:

```bash
npm run dev
```

## Test

Run:

```bash
npm test
```

The tests check the API health route and verify that the contact API rejects missing fields and invalid email addresses. These validation tests do not require a live database connection.

## API documentation

### Health check

- **Method:** GET
- **URL:** `/api/health`
- **Success:** `200 OK`

Example response:

```json
{
  "success": true,
  "message": "Portfolio API is running"
}
```

### Submit contact message

- **Method:** POST
- **URL:** `/api/contact`
- **Content-Type:** `application/json`
- **Success:** `201 Created`

Request body:

```json
{
  "name": "Sam Taylor",
  "email": "sam@example.com",
  "subject": "Internship opportunity",
  "message": "I would like to discuss an opportunity."
}
```

Successful response:

```json
{
  "success": true,
  "message": "Thanks! Your message has been saved.",
  "data": {
    "id": "MongoDB-generated-id"
  }
}
```

Validation errors return `400 Bad Request`. Contact submissions are rate-limited to help prevent abuse. A database connection is required for successful message storage.

## Project structure

```text
personal-portfolio-website/
├── public/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── src/
│   ├── config/
│   │   └── db.js
│   ├── models/
│   │   └── Contact.js
│   ├── routes/
│   │   └── contactRoutes.js
│   └── app.js
├── tests/
│   └── contact.test.js
├── .env.example
├── .gitignore
├── package.json
├── server.js
├── API_DOCUMENTATION.md
└── README.md
```

## Customize before submission

This is a ready-to-run starter portfolio using sample identity and project content. Before submitting, edit `public/index.html` and replace **Alex Morgan**, the sample email address, location, skills and sample projects with your own information. Add links to your real GitHub repositories and live projects if available.

## Database design

The `Contact` collection stores:

| Field | Type | Purpose |
|---|---|---|
| name | String | Sender's name |
| email | String | Sender's email |
| subject | String | Optional subject |
| message | String | Contact message |
| createdAt | Date | Automatically created timestamp |
| updatedAt | Date | Automatically updated timestamp |

## Security and validation

- Helmet adds common HTTP security headers.
- Express JSON body size is limited to 10 KB.
- Contact submissions are rate-limited.
- Server validates required fields, email format and field lengths.
- MongoDB credentials belong in `.env`, which is excluded from Git.

## Notes

This project is intended as an internship learning submission. Do not publish real personal contact details or database credentials in a public repository. Add your own project screenshots and a short demo recording before uploading if your internship portal requests them.
