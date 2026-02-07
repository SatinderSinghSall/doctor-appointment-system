# 🏥 DoctorAB – Full-Stack Doctor Appointment Booking System

A complete **MERN Stack Doctor Appointment Booking Platform** that allows **patients, doctors, and admins** to manage medical appointments seamlessly.

This project includes:

✅ Patient Web App
✅ Doctor/Admin Dashboard
✅ Backend API Server
✅ Authentication & Authorization
✅ Payments (Stripe + Razorpay)
✅ Cloud Image Uploads
✅ Role-based access

---

## 🚀 Tech Stack

### Frontend

- ⚛️ React (Vite)
- 🎨 Tailwind CSS
- React Context API
- Axios

### Backend

- 🟢 Node.js
- 🚂 Express.js
- 🍃 MongoDB + Mongoose
- JWT Authentication
- Multer (file uploads)
- Cloudinary (image storage)

### Payments

- 💳 Stripe
- 💳 Razorpay

---

# 📂 Project Structure

```
prescripto-full-stack
│
├── admin        → Admin/Doctor dashboard (React)
├── frontend     → Patient website (React)
├── backend      → Node + Express API server
└── assets       → Static images/icons
```

---

# ✨ Features

## 👤 Patient Features

- Register/Login
- Browse doctors by specialty
- View doctor profiles
- Book appointments
- Online payment
- View appointments history
- Edit profile

## 👨‍⚕️ Doctor Features

- Doctor dashboard
- View appointments
- Update availability
- Manage profile
- Earnings tracking

## 🛠 Admin Features

- Add/Edit/Delete doctors
- Manage users
- View all appointments
- Dashboard analytics
- Earnings overview

## 🔐 Security

- JWT based authentication
- Role-based authorization
- Protected routes
- Secure password hashing

---

# ⚙️ Installation Guide

## 1️⃣ Clone Repository

```bash
git clone <your-repo-url>
cd prescripto-full-stack
```

---

# 🔹 Backend Setup

### Navigate to backend

```bash
cd backend
```

### Install dependencies

```bash
npm install
```

### Create `.env`

```env
PORT=5000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key

CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_SECRET_KEY=your_secret

STRIPE_SECRET_KEY=your_stripe_secret
RAZORPAY_KEY_ID=your_key
RAZORPAY_KEY_SECRET=your_secret
```

### Start server

```bash
npm run dev
```

or

```bash
npm start
```

Server runs on:

```
http://localhost:5000
```

---

# 🔹 Frontend (Patient App)

```bash
cd frontend
npm install
npm run dev
```

Runs on:

```
http://localhost:5173
```

---

# 🔹 Admin/Doctor Dashboard

```bash
cd admin
npm install
npm run dev
```

Runs on:

```
http://localhost:5174
```

---

# 🗄 Database Models

## User

- name
- email
- password
- phone
- image

## Doctor

- name
- specialty
- experience
- fees
- availability
- image

## Appointment

- userId
- doctorId
- date
- time
- payment status
- booking status

---

# 🔌 API Routes

## User Routes

```
POST   /api/user/register
POST   /api/user/login
GET    /api/user/profile
POST   /api/user/book-appointment
```

## Doctor Routes

```
GET    /api/doctor/list
GET    /api/doctor/profile/:id
POST   /api/doctor/update
```

## Admin Routes

```
POST   /api/admin/add-doctor
GET    /api/admin/all-appointments
GET    /api/admin/dashboard
```

---

# 💳 Payment Flow

1. User selects appointment
2. Choose Stripe or Razorpay
3. Payment verified on backend
4. Appointment confirmed

---

# 🖼 UI Overview

### Patient Website

- Home
- Doctors
- Book Appointment
- My Appointments
- Profile

### Admin Panel

- Dashboard
- Doctors List
- Add Doctor
- Appointments

---

# 🧪 Testing

```bash
npm run lint
```

Test APIs with:

- Postman
- Thunder Client

---

# 🚀 Deployment

## Frontend

- Vercel / Netlify

## Backend

- Render / Railway / VPS

### Build command

```bash
npm run build
```

---

# 🛠 Scripts

## Backend

```
npm run dev
npm start
```

## Frontend/Admin

```
npm run dev
npm run build
```

---

# 📸 Screenshots (Optional)

Will update soon.

```
/screenshots/home.png
/screenshots/admin.png
```

---

# 👨‍💻 Author

**Satinder Singh Sall**

GitHub:

---

# 📄 License

MIT License
