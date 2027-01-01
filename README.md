# Library Management System API

A REST API built with Node.js, Express, MongoDB and Mongoose. It supports full CRUD operations for books and library members.

## Requirements

- Node.js 18 or later
- MongoDB running locally, or a MongoDB Atlas connection string
- Postman (for testing)

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root by copying `.env.example`.
3. Set `MONGODB_URI` to your local MongoDB URL or MongoDB Atlas connection string.
4. Start the server:

   ```bash
   npm run dev
   ```

The API runs at `http://localhost:5000` by default.

## API endpoints

All successful responses are JSON. Replace `:id` with the MongoDB document ID.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/books` | Add a book |
| GET | `/api/books` | List all books |
| GET | `/api/books/:id` | Get one book |
| PUT/PATCH | `/api/books/:id` | Update a book |
| DELETE | `/api/books/:id` | Delete a book |
| POST | `/api/members` | Add a member |
| GET | `/api/members` | List all members |
| GET | `/api/members/:id` | Get one member |
| PUT/PATCH | `/api/members/:id` | Update a member |
| DELETE | `/api/members/:id` | Delete a member |

## Example request bodies

### Create a book

```json
{
  "title": "Things Fall Apart",
  "author": "Chinua Achebe",
  "isbn": "9780385474542",
  "publishedYear": 1958,
  "available": true
}
```

`available` is optional and defaults to `true`.

### Create a member

```json
{
  "name": "Abebe Kebede",
  "email": "abebe@example.com",
  "phone": "+251911123456"
}
```

## Validation and errors

- Required fields and data types are checked before saving.
- ISBN values and member email addresses must be unique.
- Email addresses are stored in lowercase.
- `400 Bad Request` is returned for invalid input, invalid IDs, and duplicate ISBN/email values.
- `404 Not Found` is returned when a valid ID does not match a record or a route does not exist.
- Unexpected errors return `500 Internal Server Error` as JSON; they do not crash the app.

## Postman testing

Import `postman/Library-Management-System.postman_collection.json` into Postman. Run the requests in order:
1. Create a book and a member.
2. Copy each returned `_id` into the matching `bookId` or `memberId` collection variable.
3. Test list, get-by-ID, update, and delete.
4. Try creating a second book with the same ISBN and a second member with the same email; both should return status 400.

Base URL collection variable defaults to `http://localhost:5000`.

## Notes

This project intentionally has no frontend. Do not commit your `.env` file or database credentials to GitHub.
