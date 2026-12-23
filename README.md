# Happy Hands

A MERN platform that connects families with verified caretakers for elder care, pet care and childcare.

## Features

- JWT authentication with role-based access (customer, caretaker, admin)
- Caretaker onboarding and profiles with reviews
- Caretaker listing, filterable by care type
- Scheduled and urgent bookings across full-day, full-night, afternoon and evening shifts, with optional custom times
- Booking requests that caretakers can accept or decline
- Overlap checks that block conflicting bookings and auto-cancel clashing pending requests

**In progress:** real-time chat between customers and caretakers.

## Tech Stack

| Layer    | Tools                                                                        |
| -------- | ---------------------------------------------------------------------------- |
| Frontend | React, Vite, Redux Toolkit, redux-persist, React Router, Axios, Tailwind CSS |
| Backend  | Node.js, Express (ES modules), JWT                                           |
| Database | MongoDB Atlas, Mongoose                                                      |

## Data Models

`User`, `Caretaker`, `Booking`, `Review`, `Message`

## Getting Started

You need Node.js and a MongoDB Atlas connection string.

```bash
git clone <repo-url>
cd <project-folder>
```

Create a `.env` file for the backend:

```env
PORT=8000
MONGO_URI=<your-mongodb-uri>
JWT_SECRET=<your-secret>
```

Run these in both the backend and frontend folders:

```bash
npm install
npm run dev
```

## API Overview

| Method | Endpoint                   | Purpose                       |
| ------ | -------------------------- | ----------------------------- |
| GET    | `/caretakers/:id`          | View a caretaker              |
| GET    | `/caretakers/profile`      | Logged-in caretaker's profile |
| POST   | `/caretakers/onboarding`   | Create a caretaker profile    |
| PUT    | `/caretakers/edit-profile` | Update a caretaker profile    |
| POST   | `/bookings`                | Create a booking              |
| GET    | `/bookings/my`             | Customer's bookings           |
| GET    | `/bookings/caretaker`      | Caretaker's booking requests  |
| PATCH  | `/bookings/:id/status`     | Update booking status         |
| GET    | `/reviews/caretaker/:id`   | Reviews for a caretaker       |

## Author

[Purbasha222](https://github.com/Purbasha222)
