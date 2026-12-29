# Wanderlust

A stay-listing web application where users can browse property listings, create an account, add their own listings and leave reviews. Built as a full-stack, server-rendered Node.js application.

## Live Demo

https://wanderlust-vedant.onrender.com

> Hosted on Render free tier — the first load after inactivity can take about a minute while the service wakes up.

## Features

- Browse and view property listings
- User sign-up, login and logout with session-based authentication (Passport)
- Create, edit and delete listings
- Add and delete reviews on listings
- Image uploads handled through Cloudinary
- Flash messages for user feedback
- Request validation with schemas and custom middleware
- Server-rendered pages with EJS templates and layouts

## Tech Stack

- **Runtime / framework:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Views:** EJS with ejs-mate layouts
- **Authentication:** Passport, express-session, connect-flash
- **Media:** Cloudinary

## Project Structure

```
.
├── app.js            # App entry point: middleware, routes, DB connection
├── controler/        # Route handler logic
├── init/             # Database seed / init scripts
├── middleware.js     # Auth and validation middleware
├── models/           # Mongoose models: listing, review, user
├── public/           # Static assets (CSS, client JS)
├── routes/           # Express routes: listing, review, user
├── schema.js         # Validation schemas
├── utils/            # Helpers, including Cloudinary config
└── views/            # EJS templates
```

## Getting Started

### Prerequisites

- Node.js and npm
- A MongoDB database (local or MongoDB Atlas)
- A Cloudinary account for image uploads

### Setup

```bash
git clone https://github.com/vedantnayse2005-web/Wanderlust.git
cd Wanderlust
npm install
```

Copy `.env.example` to `.env` and fill in your own values (database connection, session secret and Cloudinary credentials). Never commit your real `.env` file.

### Run

```bash
node app.js
```

Then open the local address printed in your terminal.

## Author

**Vedant Nayse** — [GitHub](https://github.com/vedantnayse2005-web)
