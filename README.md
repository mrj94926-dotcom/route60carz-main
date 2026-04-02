# Route60 Carz – Car Dealership Web Platform

## Project Overview

**Route60 Carz** is a full-stack web application built for a car dealership to manage and showcase vehicle inventory online.
The platform allows administrators to manage listings while customers can browse available cars easily.

This project was developed and delivered as a **client project by Uprigt Digital Solutions**.

---

## Features

### Public Website

* Browse available car inventory
* View car details and image gallery
* Modern responsive UI
* Fast page loading

### Admin Dashboard

* Secure admin login
* Add new car listings
* Edit vehicle information
* Upload and manage images
* Delete outdated listings
* Manage inventory dynamically

### Authentication

* Email/password authentication
* Google OAuth login support
* OTP verification system
* Admin authentication middleware

---

## Tech Stack

**Frontend**

* Next.js
* React
* TypeScript
* TailwindCSS

**Backend**

* Next.js API routes
* Node.js

**Database**

* Neon PostgreSQL

**Deployment**

* Render / Cloud Hosting

**Authentication**

* JWT
* Google OAuth

---

## Project Structure

```
route60carz/
│
├── src/
│   ├── app/           # Next.js app router
│   ├── components/    # UI components
│   ├── hooks/         # custom hooks
│   ├── context/       # authentication context
│   └── lib/           # database utilities
│
├── scripts/           # database setup & migration
├── public/            # static assets
└── package.json
```

---

## Environment Variables

Required environment variables:

```
DATABASE_URL=
JWT_SECRET=
NEXT_PUBLIC_ADMIN_EMAIL=
NEXT_PUBLIC_ADMIN_PASSWORD=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
EMAIL_USER=
EMAIL_PASS=
GOOGLE_REFRESH_TOKEN=
```

---

## Installation

Clone the repository:

```
git clone https://github.com/Uprigt-tech/route60carz.git
cd route60carz
```

Install dependencies:

```
npm install
```

Run development server:

```
npm run dev
```

Build for production:

```
npm run build
npm start
```

---

## Deployment

The application can be deployed on platforms such as:

* Render
* Vercel
* AWS EC2
* VPS servers

Example Render configuration:

```
Build Command: npm install && npm run build
Start Command: npm start
```

---

## Security Notes

* Environment variables must never be committed to the repository.
* Admin credentials should be updated in production.
* JWT secret must be replaced with a strong key.

---

## Project Delivery

**Client:** Route60 Carz
**Developed by:** Uprigt Digital Solutions
**Project Type:** Full-Stack Web Application
**Status:** Completed & Deployed

---

## License

This project was developed as a custom client solution and is not intended for public redistribution without permission.

---

## Author

**UPRIGT**
- Uprigt Digital Solutions
