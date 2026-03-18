# Movie Watchlist Backend

Backend API for movie watchlist management built with Express, Prisma, and PostgreSQL.

## Tech Stack

- Node.js
- Express
- Prisma
- PostgreSQL
- JWT authentication
- Zod validation

## Run Locally

1. Install dependencies

```bash
npm install
```

2. Configure environment variables in .env

```env
DATABASE_URL=your_postgres_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
NODE_ENV=development
```

3. Generate Prisma client

```bash
npx prisma generate
```

4. Run migrations

```bash
npx prisma migrate dev --name init
```

5. Optional: seed sample movies

```bash
npm run seed:movies
```

6. Start development server

```bash
npm run dev
```

Server runs on:

- http://localhost:8000

## API Base Paths

- /auth
- /movies
- /watchlist

## Authentication

Protected routes use auth middleware and accept JWT from:

- Authorization header: Bearer <token>
- Cookie: jwt

## Endpoints

### Auth

#### POST /auth/register
Create a user account.

Request body:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

Success response (201):

```json
{
  "status": "success",
  "data": {
    "user": {
      "id": "uuid",
      "name": "John Doe",
      "email": "john@example.com"
    }
  },
  "token": "jwt_token"
}
```

#### POST /auth/login
Login with email and password.

Request body:

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

Success response (201):

```json
{
  "status": "success",
  "data": {
    "user": {
      "id": "uuid",
      "email": "john@example.com"
    },
    "token": "jwt_token"
  }
}
```

#### POST /auth/logout
Logout current user (clears jwt cookie).

Success response (200):

```json
{
  "status": "success",
  "message": "Logged out successfully"
}
```

### Movies

#### GET /movies/
Health/sample route.

Success response (200):

```json
{
  "message": "Hello World!"
}
```

### Watchlist (Protected)

All watchlist endpoints require authentication.

Watchlist validation:

- movieId: UUID (required in create)
- status: one of PLANNED, WATCHING, COMPLETED, DROPPED
- rating: integer 1 to 10
- notes: string

#### POST /watchlist/
Add movie to current user watchlist.

Request body:

```json
{
  "movieId": "uuid",
  "status": "PLANNED",
  "rating": 8,
  "notes": "Will watch this weekend"
}
```

Success response (201):

```json
{
  "status": "success",
  "data": {
    "watchlistItem": {
      "id": "uuid",
      "userId": "uuid",
      "movieId": "uuid",
      "status": "PLANNED",
      "rating": 8,
      "notes": "Will watch this weekend"
    }
  }
}
```

Possible errors:

- 400 Movie already in the watchlist
- 404 Movie not found

#### PUT /watchlist/:id
Update an existing watchlist item (owner only).

Request body example:

```json
{
  "status": "COMPLETED",
  "rating": 9,
  "notes": "Great movie"
}
```

Success response (200):

```json
{
  "status": "success",
  "data": {
    "watchlistItem": {
      "id": "uuid",
      "userId": "uuid",
      "movieId": "uuid",
      "status": "COMPLETED",
      "rating": 9,
      "notes": "Great movie"
    }
  }
}
```

Possible errors:

- 403 Not allowed to update this watchlist item
- 404 Watchlist item not found

#### DELETE /watchlist/:id
Delete a watchlist item (owner only).

Success response (200):

```json
{
  "status": "success",
  "message": "Movie removed from watchlist"
}
```

Possible errors:

- 403 Not allowed to update this watchlist item
- 404 Watchlist item not found

## NPM Scripts

- npm run dev: Start server with nodemon
- npm run seed:movies: Seed sample movies

## Notes

- This README reflects the current implemented endpoints in the codebase.
- If you add new routes/controllers, update this documentation to keep it accurate.
