# Blog App

A simple blog where you can write, read and delete posts. Built for learning server-side rendering with **Node.js, Express, MongoDB and EJS**.

## Features

- Create a new post
- Read every post on its own page
- Delete posts
- About and Contact pages
- Server-side rendered views with EJS partials (shared header and footer)

## Tech stack

| Layer | Technology |
|---|---|
| Server | Node.js, Express |
| Views | EJS templates |
| Database | MongoDB (Mongoose) |

## Getting started

```bash
npm install
cp .env.example .env   # then put your MongoDB connection string in .env
npm start              # http://localhost:3000
```

## Routes

| Method | Route | Description |
|---|---|---|
| GET | `/` | Home page with all posts |
| GET | `/create` | Form for a new post |
| POST | `/create` | Save a new post |
| GET | `/posts/:id` | Read a single post |
| DELETE | `/posts/:id` | Delete a post |
| GET | `/about`, `/contact` | Static pages |

## License

MIT
