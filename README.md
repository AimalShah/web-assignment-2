# Online Bookstore Management API

**Course:** Web Technologies (CS 224)  
**Assignment:** 02  
**Instructor:** Mr. Mohammad  

---

## Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment
Edit `.env` file:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/bookstore
```
For MongoDB Atlas, replace `MONGODB_URI` with your Atlas connection string.

### 3. Start Server
```bash
npm run dev    # with nodemon
# or
npm start      # production
```

Server runs at `http://localhost:5000`.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/books` | Get all books (supports search & pagination) |
| GET | `/api/books/:id` | Get a single book by ID |
| POST | `/api/books` | Add a new book |
| PUT | `/api/books/:id` | Update an existing book |
| DELETE | `/api/books/:id` | Delete a book |

### HTTP Status Codes
- `200` – Success (GET, PUT, DELETE)
- `201` – Created (POST)
- `400` – Bad Request (validation errors)
- `404` – Not Found (invalid ID)

---

## Example Requests

### GET all books with pagination
```
GET /api/books?page=1&limit=5
```

### Search by author and genre
```
GET /api/books?author=Rowling&genre=Fantasy
```

### POST a new book
```json
POST /api/books
{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "genre": "Fiction",
  "price": 12.99,
  "publishedDate": "1925-04-10",
  "inStock": true
}
```

### PUT update a book
```json
PUT /api/books/647abc123def456
{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "genre": "Classic Fiction",
  "price": 15.99,
  "inStock": false
}
```

### DELETE a book
```
DELETE /api/books/647abc123def456
```

---

## Project Structure

```
├── server.js          # Entry point, middleware, DB connection
├── package.json       # Dependencies and scripts
├── .env               # Environment variables
├── models/
│   └── Book.js        # Mongoose schema
└── routes/
    └── books.js       # Route handlers
```

## Features Implemented

1. **CRUD Operations** – Create, Read, Update, Delete books
2. **RESTful API** – Proper HTTP methods and status codes
3. **MongoDB Schema** – Full validation with required fields
4. **Search** – Filter by author and genre via query params
5. **Pagination** – Paginate large book lists (`page` & `limit` params)
6. **Request Logging** – Middleware logs method, endpoint, and timestamp
7. **Error Handling** – Global error handler with JSON responses
8. **Environment Config** – dotenv for port and MongoDB URI
