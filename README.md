# CineBook – Movie Booking System

CineBook is a **full-stack** movie ticket booking web application built with React, Node.js, Express and MongoDB.

It lets users browse movies, select a theatre and seats, make bookings and view their booking history in a responsive dark-themed UI.

🔗 **Live Demo:** <add-your-deployed-link-here>

---

## Features

- Login & Register UI
- Browse Movies
- Theatre Selection
- Interactive Seat Booking
- Payment UI
- Booking Confirmation
- My Bookings (booking history)
- MongoDB Atlas integration for storing bookings
- Responsive Dark Theme UI

---

## Tech Stack

**Frontend:** React.js, Vite, JavaScript, CSS

**Backend:** Node.js, Express.js

**Database:** MongoDB Atlas, Mongoose

---

## Project Structure

```
movie-booking-system/
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── .env            (not committed)
│
├── src/
│   ├── App.jsx
│   └── components/
│
├── public/
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/SahilLokwani77/movie-booking-system.git
cd movie-booking-system
```

### 2. Run the frontend

```bash
npm install
npm run dev
```

The frontend runs on `http://localhost:5173`

### 3. Run the backend

Open a second terminal:

```bash
cd backend
npm install
npx nodemon server.js
```

The backend runs on `http://localhost:5000`

### 4. Environment variables

Create a `.env` file inside the `backend` folder:

```
MONGO_URI=your_mongodb_connection_string
```

---

## Database

MongoDB Atlas is used to store booking data.

Collections:
- `bookings`

---

## Future Improvements

- Real authentication (JWT)
- Razorpay / Stripe payment integration
- Admin dashboard
- Movie API integration
- Email ticket confirmation

---

## Screenshots

(Purane README ka Screenshots wala poora section yahan waise hi rehne do)

---

Made by [Sahil Lokwani](https://github.com/SahilLokwani77)
