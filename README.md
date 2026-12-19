# Connectly — Mini Social Media Platform

Connectly is a full-stack Instagram-inspired social media web application built with **HTML5, CSS3, Vanilla JavaScript, Node.js, Express.js, MongoDB, Mongoose, JWT, bcrypt, and Multer**.

## Features

- **Authentication**: User registration, login (username or email), bcrypt password hashing, JWT authentication, and protected routes.
- **User Profiles**: Profile picture upload, bio and profile editing, post count, followers/following counts, and follower/following modals.
- **Posts & Media**: Image upload with Multer (JPEG, PNG, WebP, GIF up to 5 MB), captions, edit/delete own posts, and post detail modal.
- **Social Feed**: Reverse-chronological feed with *For You* and *Following* tabs, refresh, likes/unlikes, and comments.
- **Follow System**: Follow/unfollow users with duplicate & self-follow prevention.
- **Explore & Search**: Real-time search by username or full name plus recommended user cards.
- **Notifications**: Real-time notification list and unread count badge for likes, comments, and new followers.
- **Responsive & Themeable UI**: Desktop sidebar, mobile top/bottom navigation, and Light/Dark mode toggle.

## Project Structure

```
connectly/
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── profile.html
│   ├── create-post.html
│   ├── explore.html
│   ├── notifications.html
│   ├── css/styles.css
│   ├── js/
│   └── assets/
├── backend/
│   ├── config/
│   ├── models/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── uploads/
│   └── server.js
├── package.json
├── .env.example
└── README.md
```

## Setup Instructions

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment variables**
   Copy `.env.example` to `.env` and update values as needed:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://127.0.0.1:27017/connectly
   JWT_SECRET=your_strong_secret_here
   JWT_EXPIRES_IN=7d
   NODE_ENV=development
   ```
   > Note: In development (`NODE_ENV=development`), if a local MongoDB daemon is not running on `MONGODB_URI`, Connectly automatically falls back to `mongodb-memory-server` so you can still run and test the full Mongoose/MongoDB stack immediately.

3. **Seed sample data (optional, requires persistent MongoDB)**
   ```bash
   npm run seed
   ```
   Demo credentials created by the seed script:
   - Username: `alex_morgan` (or `maya_lin`, `liam_patel`, `sofia_chen`)
   - Password: `Password123!`

4. **Start the server**
   ```bash
   npm start
   ```
   Open [http://localhost:5000](http://localhost:5000) in your browser.

## REST API Reference

### Authentication
- `POST /api/auth/register` — Register a new user (`username`, `fullName`, `email`, `password`)
- `POST /api/auth/login` — Login with `identifier` (email or username) and `password`
- `GET /api/auth/me` — Get current authenticated user profile & counts *(Protected)*

### Users
- `GET /api/users/search?q=` — Search users by username or full name
- `GET /api/users/:username` — Get user profile and their posts
- `PUT /api/users/profile` — Update own profile & optional `profilePicture` upload *(Protected)*
- `POST /api/users/:id/follow` — Follow a user *(Protected)*
- `DELETE /api/users/:id/follow` — Unfollow a user *(Protected)*
- `GET /api/users/:id/followers` — List followers of a user
- `GET /api/users/:id/following` — List users followed by a user

### Posts, Likes & Comments
- `POST /api/posts` — Create a post with `image` file and `caption` *(Protected)*
- `GET /api/posts` — List feed posts (`?feed=all|following&page=1&limit=20`)
- `GET /api/posts/:id` — Get single post with full comments
- `PUT /api/posts/:id` — Edit own post caption *(Protected)*
- `DELETE /api/posts/:id` — Delete own post *(Protected)*
- `POST /api/posts/:id/like` — Like a post *(Protected)*
- `DELETE /api/posts/:id/like` — Unlike a post *(Protected)*
- `POST /api/posts/:id/comments` — Add a comment *(Protected)*
- `GET /api/posts/:id/comments` — Get comments for a post
- `DELETE /api/comments/:id` — Delete own comment *(Protected)*

### Notifications
- `GET /api/notifications` — Get notifications and unread count *(Protected)*
- `PUT /api/notifications/:id/read` — Mark a notification (or `all`) as read *(Protected)*
