A simple file-based REST API for managing a collection of books using Express.js and JSON file storage.


- ✅ GET all books
- ✅ GET available books only
- ✅ POST new books with auto-increment IDs
- ✅ PUT to update book details
- ✅ DELETE books by ID
- ✅ Graceful error handling
- ✅ File-based persistence (no database required)
\\\`bash
npm install
\\\`

\\\`bash
npm start
npm run dev
\\\`

The server will start on http://localhost:3001
Returns all books in the collection.

\\\`bash
curl http://localhost:3001/books
\\\`
\\`json
[
  {
    "id": 1,
    "title": "Atomic Habits",
    "author": "James Clear",
    "available": true
  }
]
\\\`
Returns only books that are available.

\\\`bash
curl http://localhost:3001/books/available
\\\`
Creates a new book with an auto-incremented ID.

\\\`bash
curl -X POST http://localhost:3001/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Clean Code",
    "author": "Robert C. Martin",
    "available": true
  }'
\\\`
\\\`json
{
  "id": 3,
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "available": true
}
\\\`
Updates a book by ID. You can update any combination of fields.

\\\`bash
curl -X PUT http://localhost:3001/books/1 \
  -H "Content-Type: application/json" \
  -d '{
  "available": false
  }'
\\\`
Deletes a book by ID.

\\\`bash
curl -X DELETE http://localhost:3001/books/1
\\\`
\\\`json
{
  "message": "Book deleted successfully",
  "book": {
    "id": 1,
    "title": "Atomic Habits",
    "author": "James Clear",
    "available": true
  }
}
\\\`
The API handles various error scenarios:

- *400 Bad Request*: Missing required fields or invalid ID format
- *404 Not Found*: Book ID doesn't exist
- *500 Internal Server Error*: File I/O errors or server issues

Example error response:
\\\`json
{
  "error": "Book not found"
}
\\\`

\\\`
.
├── server.js       # Main Express application
├── books.json      # Book data storage
├── package.json    # Dependencies and scripts
└── README.md       # This file
\\\`
- All data is persisted to books.json
- IDs are auto-incremented based on the highest existing ID
- The available field is required when creating books
- Partial updates are supported on PUT requests