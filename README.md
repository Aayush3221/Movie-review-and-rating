# CineScope - Movie Review & Rating Website

A full-stack movie review and rating web application built with **Node.js**, **Express.js**, and **local JSON file storage** (no external database). Designed as a college project with a professional Netflix-style dark UI.

---

## Features

- **Home page** with a featured hero banner, trending, latest, and top-rated sections
- **Movie search** by title, director, cast, or synopsis
- **Movie details page** with synopsis, cast, director, genres, and reviews
- **User Login & Signup** with bcrypt password hashing and JWT authentication
- **User Profile** with editable name, bio, avatar, and password change
- **Reviews** - add, edit, and delete your own reviews (one review per movie per user)
- **1-5 Star Rating System** - movies show an average rating computed from all reviews
- **Watchlist** - add/remove movies to watch later
- **Favorites** - mark your favorite movies
- **Trending Movies** section
- **Categories** page to browse movies by genre
- **Admin Dashboard** - manage users (promote/demote/delete), movies (add/edit/delete), and reviews (remove any)
- **Form validation** and error handling on both client and server
- **Loading animations** (skeletons + spinner overlay)
- **Toast notifications** for user feedback
- **Responsive design** - works on mobile, tablet, and desktop

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, vanilla JavaScript (no framework) |
| Backend | Node.js, Express.js |
| Data Storage | Local JSON files via the Node.js `fs` module |
| Auth | bcryptjs (password hashing) + jsonwebtoken (JWT sessions) |

**No database is used.** All data is stored in JSON files under the `data/` folder.

---

## Project Structure

```
movie-review-app/
├── client/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── api.js        # fetch wrapper + auth header
│   │   ├── app.js       # bootstrap (navbar, mobile menu, search)
│   │   ├── auth.js      # client-side auth state
│   │   ├── components.js # reusable UI (cards, stars, modal, toasts)
│   │   ├── pages.js     # page renderers for each route
│   │   ├── router.js    # hash-based router
│   │   └── toast.js     # toast notifications
│   └── index.html
├── server/
│   ├── routes/
│   │   ├── admin.js     # admin dashboard endpoints
│   │   ├── auth.js      # signup, login, me
│   │   ├── lists.js     # watchlist + favorites
│   │   ├── movies.js    # movie CRUD + search/filter
│   │   ├── profile.js   # profile view/edit + password change
│   │   └── reviews.js   # review CRUD
│   ├── utils/
│   │   ├── auth.js       # JWT helpers + middleware
│   │   ├── db.js         # JSON file read/write helpers
│   │   ├── seed.js       # first-run seeding (movies + admin)
│   │   └── seedMovies.js # bundled starter movie catalog
│   └── index.js          # Express app entry point
├── data/
│   ├── users.json
│   ├── movies.json
│   ├── reviews.json
│   ├── watchlist.json
│   └── favorites.json
├── .env
├── .gitignore
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher (tested on Node 22)

### Installation & Running

```bash
# 1. Install dependencies
npm install

# 2. Start the server
npm start
```

Then open your browser to: **http://localhost:3000**

That's it - no database setup, no environment configuration needed. The JSON data files are created and seeded automatically on first run.

---

## Default Admin Account

An admin account is created automatically on first run using the credentials in `.env`:

```
Email:    admin@cinescope.local
Password: admin123
```

Log in with these credentials to access the **Admin Dashboard** at `#/admin`, where you can manage users, movies, and reviews.

You can change the admin email/password by editing `.env` **before** the first run. If an admin account already exists, changing `.env` will not overwrite it (delete `data/users.json` to re-seed).

---

## Configuration (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Port the server listens on |
| `NODE_ENV` | `development` | Environment mode |
| `JWT_SECRET` | (see .env) | Secret key for signing JWT tokens |
| `JWT_EXPIRES_IN` | `7d` | How long login tokens stay valid |
| `ADMIN_EMAIL` | `admin@cinescope.local` | Seeded admin email |
| `ADMIN_PASSWORD` | `admin123` | Seeded admin password |

---

## API Reference

All API routes are prefixed with `/api`.

### Auth
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/signup` | Public | Register a new user |
| POST | `/api/auth/login` | Public | Log in |
| GET | `/api/auth/me` | User | Get current user |

### Movies
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/movies` | Public | List/search/filter movies (`?q=`, `?category=`, `?trending=true`, `?sort=`) |
| GET | `/api/movies/categories` | Public | List all categories |
| GET | `/api/movies/:id` | Public | Get one movie |
| POST | `/api/movies` | Admin | Create a movie |
| PUT | `/api/movies/:id` | Admin | Update a movie |
| DELETE | `/api/movies/:id` | Admin | Delete a movie + related data |

### Reviews
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/reviews` | Public | List reviews (`?movieId=`, `?userId=`) |
| POST | `/api/reviews` | User | Create a review (one per user per movie) |
| PUT | `/api/reviews/:id` | Owner/Admin | Update a review |
| DELETE | `/api/reviews/:id` | Owner/Admin | Delete a review |

### Lists (Watchlist & Favorites)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/lists/watchlist` | User | Get your watchlist |
| POST | `/api/lists/watchlist` | User | Add to watchlist |
| DELETE | `/api/lists/watchlist/:movieId` | User | Remove from watchlist |
| GET | `/api/lists/favorites` | User | Get your favorites |
| POST | `/api/lists/favorites` | User | Add to favorites |
| DELETE | `/api/lists/favorites/:movieId` | User | Remove from favorites |

### Profile
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/profile` | User | Get profile + stats |
| PUT | `/api/profile` | User | Update name/bio/avatar |
| PUT | `/api/profile/password` | User | Change password |

### Admin
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/admin/stats` | Admin | Dashboard counts |
| GET | `/api/admin/users` | Admin | List all users |
| PUT | `/api/admin/users/:id` | Admin | Update a user (role, profile) |
| DELETE | `/api/admin/users/:id` | Admin | Delete a user + their data |
| GET | `/api/admin/reviews` | Admin | List all reviews |
| DELETE | `/api/admin/reviews/:id` | Admin | Remove any review |

---

## How Data Storage Works

All data is stored in JSON files in the `data/` directory:

- **`users.json`** - registered users (with bcrypt-hashed passwords) and the admin
- **`movies.json`** - the movie catalog (seeded with 18 starter movies on first run)
- **`reviews.json`** - user reviews with 1-5 star ratings
- **`watchlist.json`** - user watchlist entries
- **`favorites.json`** - user favorite entries

The server reads and writes these files using Node's `fs` module (see `server/utils/db.js`). There is no database connection, no ORM, and no external data service. Restarting the server preserves all data because it is written to disk.

---

## Security Notes

- Passwords are hashed with **bcrypt** (`bcryptjs`) before storage - they are never stored in plain text.
- Authentication uses **JWT** (JSON Web Tokens) stored in `localStorage` on the client.
- API routes that modify data require a valid JWT; admin routes require an admin JWT.
- Rate limiting is applied to all `/api/` routes to prevent abuse.

> This is a college project. For production use, consider moving secrets to a secure secret manager, adding CSRF protection, and using httpOnly cookies instead of localStorage for tokens.

---

## Resetting the Data

To reset all data to its initial seeded state:

1. Stop the server.
2. Delete (or empty) the files in `data/`:
   ```bash
   rm data/users.json data/movies.json data/reviews.json data/watchlist.json data/favorites.json
   ```
3. Run `npm start` again - the files will be recreated and movies + admin will be re-seeded.

---

## License

MIT - free to use for educational purposes.
