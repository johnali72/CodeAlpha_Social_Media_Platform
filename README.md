# Task 2 — Social Media Platform

Mini social network with user accounts, profiles, posts, comments, likes and follow/unfollow features.

## Requirements
- Node.js 18 or newer
- npm

## Setup
1. Extract this ZIP.
2. Open a terminal in this project folder.
3. Run `npm install`.
4. Run `npm start`.
5. Open http://localhost:3000

The server creates a local `data.json` file automatically for demo persistence. Do not use the default development setup as-is for production.

## Configuration

Before testing beyond a local demo, set a long random `JWT_SECRET` in your terminal environment. `.env.example` is a reference template; this project does not automatically load `.env` files. The included fallback secret is for local demonstration only.

## Screenshots for your submission

Capture your own screenshots after running the app: the home/dashboard screen, one successful feature workflow, and the relevant result (for example an order, post, task board, or call room). Save them in a `screenshots/` folder in your GitHub repository. Do not use mock screenshots.

## Notes
- This is a learning/demo implementation for the CodeAlpha task.
- Use a strong `JWT_SECRET` environment variable before deployment.
- For production, use HTTPS, a managed database, input validation, rate limiting, secure cookie/session handling, backups, and deployment secrets.
### Features
- User registration and sign-in
- Create posts and view a community feed
- Like/unlike posts and add comments
- Discover users and follow/unfollow
- Password hashing and JWT demo authentication

