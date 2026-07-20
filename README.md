# Lost & Found Management System

A full-stack Lost & Found Management System built with Flutter, Node.js, Express, and MongoDB.

## Features

- Beautiful Flutter UI with Material 3 design
- Lost/found item dashboard with live counts
- Search by title, description, and location
- Category filters for Electronics, Documents, Bags, Keys, Clothing, Books, and Other
- Lost/found type filtering
- Item detail view with owner and status information
- Add item form for posting lost or found items
- Node.js REST API for authentication, item posting, item search, filters, status updates, and messages
- MongoDB schemas with indexes for faster filtered search
- Seed data for quick demo testing

## Folder Structure

```text
Lost & Found
├── backend
│   ├── src
│   │   ├── config
│   │   ├── middleware
│   │   ├── models
│   │   ├── routes
│   │   ├── seed.js
│   │   └── server.js
│   ├── .env.example
│   └── package.json
└── frontend
    ├── lib
    │   └── main.dart
    └── pubspec.yaml
```

## Backend Setup

1. Open a terminal in `backend`.
2. Install dependencies:

```bash
npm install
```

3. Create `.env` from `.env.example` and update values if needed:

```bash
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/lost_found_db
JWT_SECRET=change_this_secret
CLIENT_URL=http://localhost:3000
```

4. Start MongoDB locally.
5. Add sample data:

```bash
npm run seed
```

6. Start the API:

```bash
npm run dev
```

The API will run at:

```text
http://localhost:5000
```

## API Routes

```text
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me
GET    /api/items
GET    /api/items/stats
GET    /api/items/:id
POST   /api/items
PATCH  /api/items/:id/status
GET    /api/messages
POST   /api/messages
PATCH  /api/messages/:id/read
```
