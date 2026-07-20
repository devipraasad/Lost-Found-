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

## Flutter Setup

1. Open a terminal in `frontend`.
2. If platform files are missing, generate them:

```bash
flutter create .
```

3. Install dependencies:

```bash
flutter pub get
```

4. Run the app:

```bash
flutter run
```

For Android emulator backend access, run with:

```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:5000/api
```

For desktop or web, the default API URL is:

```text
http://localhost:5000/api
```

If the backend is not running, the app automatically shows demo data so the UI can still be presented.

## Resume Description

**Lost & Found Management System | Flutter, Node.js, MongoDB**  
Built a full-stack lost and found platform with item posting, search, category filtering, status tracking, and user-to-user messaging APIs. Designed optimized MongoDB collections for fast filtered search and created a clean, responsive Flutter UI with dashboard cards, filters, item details, and posting workflow. Performed manual API and workflow testing, tracking defects to resolution.
