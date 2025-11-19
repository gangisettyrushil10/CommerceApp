# E-Commerce REST API

A fully-functioning e-commerce application REST API built with Express, 
Node.js, and PostgreSQL.

## Features

- User registration and authentication
- CRUD operations on products
- CRUD operations on user accounts
- CRUD operations on user carts
- Order placement and management
- Swagger API documentation

## Prerequisites

- Node.js (v14 or higher)
- PostgreSQL (v12 or higher)
- Git

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up your environment variables:
   ```bash
   cp .env.example .env
   ```
   Then edit `.env` with your database credentials.

4. Set up your PostgreSQL database:
   ```bash
   createdb commerce_db
   ```

5. Run the server:
   ```bash
   npm run dev
   ```

## Project Structure

```
CommerceApp/
├── src/
│   ├── config/       # Configuration files (database, etc.)
│   ├── controllers/  # Request handlers
│   ├── middleware/   # Custom middleware
│   ├── models/       # Database models/queries
│   ├── routes/       # API routes
│   ├── utils/        # Utility functions
│   └── server.js     # Main server file
├── docs/             # Swagger documentation
└── package.json
```

## API Documentation

Once the server is running, visit `http://localhost:3000/api-docs` 
for Swagger API documentation.

## License

ISC
