# Smart Parking Management System

A full-stack mobile and web application for real-time parking space booking and management.

## Features

- 🚗 Real-time parking space availability and booking
- 💳 Multi-payment gateway integration (Stripe, PayPal, Razorpay)
- 🔐 Multi-factor authentication (MFA) with QR code generation
- 👨‍💼 Admin dashboard for managing locations and bookings
- 📱 Cross-platform mobile and web support
- 🚙 Vehicle management and booking history
- 📄 PDF receipt generation and QR code scanning

## Tech Stack

### Frontend
- React Native with Expo
- React Navigation
- React Native Paper
- Axios

### Backend
- Node.js with Express.js
- MongoDB with Mongoose
- JWT Authentication
- bcryptjs for password hashing
- Speakeasy for MFA

### Payment Integration
- Stripe, PayPal, and Razorpay APIs

## Installation

### Backend Setup
```bash
cd parking-backend
npm install
cp .env.example .env  # Configure your environment variables
npm start
```

### Frontend Setup
```bash
cd parking-frontend
npm install
npm start
```

## Environment Variables

Create a `.env` file in the backend directory:
```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
STRIPE_SECRET_KEY=your_stripe_secret_key
PAYPAL_CLIENT_ID=your_paypal_client_id
RAZORPAY_KEY_ID=your_razorpay_key_id
```

## API Endpoints

- `/api/auth` - Authentication routes
- `/api/bookings` - Booking management
- `/api/payments` - Payment processing
- `/api/admin` - Admin operations
- `/api/dashboard` - Dashboard data

## License

MIT License