# GraphQL Blogging App

This is an old GraphQL blogging application built with Prisma 1 (now deprecated), GraphQL Yoga, and Apollo Client. It demonstrates a full-stack GraphQL API with user authentication, posts, comments, and real-time subscriptions.

**Note:** This application uses Prisma 1, which is deprecated. Prisma 2+ has significant changes, and this code may not work with modern Prisma versions. It's provided for educational purposes.

## Features

- User registration and authentication with JWT tokens
- Create, read, update, delete posts
- Comment on posts
- Real-time subscriptions for new posts and comments
- Pagination and filtering for queries
- Separate review website for books (in `prisma-review-website/` folder)

## Tech Stack

- **Backend:** Node.js, GraphQL Yoga, Prisma 1
- **Database:** PostgreSQL (via Prisma)
- **Authentication:** JWT, bcrypt for password hashing
- **Client:** Apollo Client for GraphQL queries/mutations/subscriptions
- **Testing:** Jest
- **Build:** Babel for transpilation

## Prerequisites

- Node.js (version 8+ recommended for this old app)
- Docker (for running Prisma locally)
- PostgreSQL database (or use the provided Docker setup)

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/kirilldevm/node-prisma-graphql-blogging-app
   cd graphql-prisma
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Set up the database:
   - For local development, use Docker Compose:
     ```bash
     cd prisma
     docker-compose up -d
     ```
   - This starts a Prisma server on port 4466 with a PostgreSQL database.

4. Deploy the Prisma datamodel:
   ```bash
   prisma deploy
   ```

## Environment Configuration

Create environment files in the `config/` directory:

- `dev.env`: For development
- `prod.env`: For production
- `test.env`: For testing

Example `dev.env`:

```
PRISMA_ENDPOINT=http://localhost:4466
PRISMA_SECRET=your-secret-here
JWT_SECRET=your-jwt-secret-here
```

## Running the Application

### Development

```bash
npm run dev
```

This starts the server with nodemon and Babel, watching for changes.

### Production

```bash
npm run build
npm start
```

The server runs on port 4000 by default, or set `PORT` environment variable.

## Testing

Run tests with:

```bash
npm test
```

Tests use Jest and set up a test database.

## API Overview

### Queries

- `users`: Get all users (with optional filtering/pagination)
- `posts`: Get all published posts
- `myPosts`: Get current user's posts
- `comments`: Get all comments
- `me`: Get current user profile
- `post(id)`: Get a specific post

### Mutations

- `createUser`: Register a new user
- `login`: Authenticate user
- `deleteUser`: Delete current user
- `updateUser`: Update user profile
- `createPost`: Create a new post
- `updatePost`: Update a post
- `deletePost`: Delete a post
- `createComment`: Add a comment to a post
- `updateComment`: Edit a comment
- `deleteComment`: Delete a comment

### Subscriptions

- `comment(postId)`: Subscribe to new comments on a post
- `post`: Subscribe to new posts
- `myPost`: Subscribe to changes on user's posts

## Project Structure

```
├── config/          # Environment configuration files
├── prisma/          # Prisma database setup
│   ├── datamodel.graphql    # Database schema
│   ├── docker-compose.yml   # Local database setup
│   └── prisma.yml           # Prisma configuration
├── prisma-review-website/   # Separate book review app
├── src/
│   ├── db.js               # Database connection (legacy)
│   ├── index.js            # Server entry point
│   ├── prisma.js           # Prisma client setup
│   ├── schema.graphql      # GraphQL schema
│   ├── server.js           # GraphQL server setup
│   ├── generated/          # Auto-generated Prisma files
│   ├── resolvers/          # GraphQL resolvers
│   └── utils/              # Utility functions
└── tests/                  # Test files and utilities
```

## Review Website

The `prisma-review-website/` folder contains a separate GraphQL API for a book review system with Books, Users, and Reviews.

To run it:

1. Set up a separate Prisma service
2. Update the endpoint in `prisma-review-website/prisma.yml`
3. Deploy the datamodel
4. Run a similar server setup

## Contributing

This is an educational project. For modern GraphQL apps, consider using:

- Prisma 2+ or other ORMs
- Apollo Server instead of GraphQL Yoga
- Modern authentication libraries

## License

ISC
