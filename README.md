# Portfolio API

REST API (Express + MongoDB) that powers a personal portfolio and its admin dashboard.

## Resources
users (auth) · projects · skills · software applications · timeline · messages

## Features
- JWT auth stored in HTTP-only cookies, bcrypt password hashing
- Image uploads to Cloudinary
- Contact-form messages + email sending (Nodemailer / SMTP)
- Centralized async error handling
- Deployed on Vercel

## Tech
Node.js · Express · MongoDB / Mongoose · JWT · Cloudinary

## Run locally
```bash
npm install
# create config/config.env with:
# PORT, MONGO_URL, FRONTEND_URL, JWT_SECRET_KEY, JWT_EXPIRES, COOKIE_EXPIRES,
# CLOUDINARY_CLOUD_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET,
# SMTP_HOST, SMTP_SERVICE, SMTP_MAIL, SMTP_PASSWORD
npm run dev
```
