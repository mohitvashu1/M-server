# M-Server — Twitter Clone Backend

Backend API for the Twitter Clone application. It provides a GraphQL API for Google sign-in, user profiles, following users, and creating/reading tweets.

## Tech stack

- **Node.js** with **TypeScript**
- **Express 4** and **Apollo Server 5** (GraphQL)
- **PostgreSQL** hosted by **Supabase**
- **Prisma ORM** (`prisma` / `@prisma/client` 6.19.x)
- **JWT** for API authentication
- **Google OAuth token verification** using Google's token-info endpoint
- **Cloudinary** for tweet image uploads

## Features

- Verify a Google ID token and issue a JWT.
- Fetch the authenticated user and users by ID.
- Follow and unfollow users.
- Create tweets, optionally with an image URL.
- Fetch all tweets, newest first.
- Resolve user profiles, followers, following, and user tweets.

## Project structure

```text
M-server/
├── prisma/
│   └── schema.prisma       # Prisma data models
├── src/
│   ├── app/
│   │   ├── user/           # User GraphQL types, queries, mutations, resolvers
│   │   ├── tweet/          # Tweet GraphQL types, queries, mutations, resolvers
│   │   └── index.ts        # Express + Apollo GraphQL server setup
│   ├── client/db/          # PrismaClient instance
│   ├── config/env.ts       # Environment validation (JWT_SECRET)
│   ├── services/           # User, tweet, JWT and Cloudinary services
│   ├── interface.ts        # Shared TypeScript interfaces
│   └── index.ts            # Server entry point
├── dist/                   # Compiled JavaScript output
├── .env                    # Local environment variables (not committed)
├── package.json
├── tsconfig.json
└── yarn.lock
```

## Requirements

- Node.js (the project was run with Node.js 24.x)
- Yarn Classic 1.22.x (the repository contains a Yarn v1 lockfile)
- A Supabase project with a PostgreSQL database
- A Google OAuth client configured in the frontend
- A Cloudinary account if tweet image uploads are used

## Getting started

### 1. Install dependencies

From the backend project directory:

```bash
yarn install
```

If Yarn is not available directly on Windows, try running it through Corepack:

```bash
corepack yarn install
```

### 2. Configure environment variables

Create a `.env` file in the project root (the same directory as `package.json`):

```env
# Server
PORT=3001

# Supabase PostgreSQL connection string
DATABASE_URL="postgresql://postgres.<PROJECT-REF>:<PASSWORD>@<POOLER-HOST>:5432/postgres"

# JWT signing secret
JWT_SECRET="replace-with-a-long-random-secret"

# Cloudinary (needed for image uploads)
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"
```

Replace every placeholder with your own values. Do not commit `.env` or expose database passwords, JWT secrets, or Cloudinary API secrets.

**Supabase connection:** Copy the PostgreSQL connection string from your Supabase project's **Connect** panel or **Project Settings → Database**. Use the connection type suitable for your environment. If using a pooler, follow Supabase's current Prisma guidance for the pooler mode and connection string. `DATABASE_URL` must be a PostgreSQL connection string; the Supabase Project URL and publishable key are not substitutes for it.

`JWT_SECRET` is required: the application throws an error during startup if it is missing. The Cloudinary variables are read by the Cloudinary service and are required when that upload service is used.

### 3. Generate Prisma Client

```bash
yarn prisma generate
```

### 4. Apply the Prisma schema to Supabase

For a new development database, this project can create/update tables from `prisma/schema.prisma` using:

```bash
yarn prisma db push
```

This schema defines the `User`, `Follows`, and `Tweet` models. Review schema changes before applying them to a database containing important data.

### 5. Run the backend

Development mode (TypeScript watch compilation):

```bash
yarn dev
```

Build TypeScript:

```bash
yarn build
```

Run the compiled server:

```bash
yarn start
```

The API listens on **port 3001**. The current `src/index.ts` uses a hardcoded port `3001`; changing the `PORT` value in `.env` alone will not change the listening port unless the entry point is updated to read `process.env.PORT`.

## GraphQL endpoint

```text
http://localhost:3001/graphql
```

The server accepts GraphQL requests at `/graphql`. Send the JWT in the HTTP `Authorization` header for authenticated operations:

```http
Authorization: Bearer <JWT>
```

## GraphQL API overview

### Queries

| Query | Arguments | Description |
|---|---|---|
| `verifyGoogleToken` | `token: String!` | Verifies a Google ID token and returns an application JWT. |
| `getCurrentUser` | None | Returns the user associated with the bearer JWT, or `null` if unauthenticated. |
| `getUserById` | `id: ID!` | Returns a user profile by ID. |
| `getAllTweets` | None | Returns all tweets ordered newest first. |

### Mutations

| Mutation | Arguments | Description |
|---|---|---|
| `followUser` | `to: ID!` | Follows the target user. Requires authentication. |
| `unfollowUser` | `to: ID!` | Unfollows the target user. Requires authentication. |
| `createTweet` | `payload: CreateTweetData!` | Creates a tweet for the authenticated user. Requires authentication. |

`CreateTweetData` contains:

```graphql
input CreateTweetData {
  content: String!
  imageURL: String
}
```

### Example: verify Google token

```graphql
query VerifyGoogleToken($token: String!) {
  verifyGoogleToken(token: $token)
}
```

The returned string is the backend JWT. Store and send it as a bearer token when calling protected operations.

### Example: get current user

```graphql
query GetCurrentUser {
  getCurrentUser {
    id
    firstName
    lastName
    email
    profileImageURL
    followers { id firstName }
    following { id firstName }
    tweets { id content imageURL createdAt }
  }
}
```

### Example: create a tweet

```graphql
mutation CreateTweet($payload: CreateTweetData!) {
  createTweet(payload: $payload) {
    id
    content
    imageURL
    createdAt
    author {
      id
      firstName
      email
    }
  }
}
```

Variables:

```json
{
  "payload": {
    "content": "Hello from my Twitter Clone!",
    "imageURL": null
  }
}
```

Include `Authorization: Bearer <JWT>` for this mutation.

## Database models

- **User**: first name, optional last name, unique email, optional profile image, timestamps, tweets, followers and following relationships.
- **Follows**: join model connecting a follower to a followed user. The pair `(followerId, followingId)` is the composite primary key.
- **Tweet**: text content, optional image URL, author relationship and timestamps.

## Notes and troubleshooting

- **`JWT_SECRET is missing in .env`** — create the root `.env` file and set `JWT_SECRET`.
- **Prisma cannot connect** — check `DATABASE_URL`, the Supabase database password, host, port, and selected connection method. Ensure the database is reachable from your network.
- **Prisma Client errors after schema changes** — run `yarn prisma generate` again.
- **Tables are missing** — run `yarn prisma db push` against the intended Supabase project.
- **Port already in use** — stop the other process using port `3001`, or update `src/index.ts` to read `process.env.PORT` before changing the `.env` value.
- **Google sign-in fails** — make sure the frontend sends a valid Google ID token to `verifyGoogleToken` and that the Google OAuth client is configured correctly.
- **Image upload fails** — verify all three Cloudinary environment variables.

## Security considerations

- Keep `.env` out of version control.
- Use a strong, private `JWT_SECRET`.
- Do not expose Cloudinary API secrets or database credentials in frontend code.
- The current GraphQL CORS configuration allows all origins (`origin: "*"`). Restrict this to your deployed frontend origin before production deployment.
- Add production-grade validation, rate limiting, logging, and error handling before exposing the API publicly.

## License

This project declares the **MIT** license in `package.json`.
