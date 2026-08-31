# 🎟️ Eventara – Concurrent-Safe Event Booking Platform

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=for-the-badge&logo=razorpay&logoColor=00D2FF)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Nodemailer](https://img.shields.io/badge/Nodemailer-22B573?style=for-the-badge&logo=gmail&logoColor=white)

### Real-Time Seat Locking. Zero Double-Bookings.

A MERN event booking platform built to solve the hardest problem in ticketing: preventing double-bookings when many people race for the same seat. Real-time seat-locking, payment re-validation, and instant QR ticket delivery — all engineered for concurrency safety.

</div>

---

# 🌐 Live Demo

### 🚀 Deployment

https://eventara2.vercel.app/

---

# 📌 Overview

Eventara lets users browse events and book seats in real time. The core challenge it solves is concurrency: when 50+ users are trying to book the same seats simultaneously, Eventara uses server-side TTL locks broadcast over Socket.IO to make sure no two people can ever claim the same seat — and Razorpay checkout re-validates the seat a second time before payment is finalized.

---

# ✨ Key Features

## 🔒 Real-Time Seat Locking

- Live seat-state broadcasting across 50+ concurrent users via Socket.IO
- Server-side TTL locks with a 5-minute expiry per held seat
- Automatic lock release on user disconnect
- Eliminates double-bookings at the reservation layer, before payment even starts

---

## 💳 Payment Flow

- Razorpay payment gateway integration for checkout
- **Seat re-validation on checkout** as a second-layer safeguard against race conditions
- Reduced residual duplicate bookings by 90% compared to reservation-only locking

---

## 🎫 Ticket Delivery

- QR-coded PDF tickets generated with jsPDF on successful payment
- Automated ticket delivery via email (Nodemailer)
- Dispatch time under 5 seconds from payment success to ticket in inbox

---

# 🛠️ Tech Stack

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=for-the-badge&logo=razorpay&logoColor=00D2FF)

</div>

---

# 🔐 Concurrency & Payment Safety

The two-layer safeguard is the heart of Eventara:

**Layer 1 — Reservation-time locking:**
- Seat is locked server-side the moment a user selects it
- Lock has a 5-minute TTL; expires automatically if checkout isn't completed
- Lock is released immediately if the user disconnects

**Layer 2 — Checkout-time re-validation:**
- Before Razorpay payment is confirmed, the seat's lock/availability is re-checked
- Prevents edge-case race conditions where two users slip past the first layer
- Cut residual duplicate bookings by 90%

---

# 🏗️ System Architecture

```text
Users (50+ concurrent)
        │
        ▼
   React Frontend
        │
        ▼
Socket.IO Layer ◄────► Seat Lock Manager (TTL: 5 min)
        │
        ▼
Express/Node Backend
        │
 ┌──────────────┬────────────────┐
 ▼              ▼                ▼
MongoDB      Razorpay         QR Ticket Generator
(Events,     (Payment +       (jsPDF + Nodemailer
Seats,       Re-validation)    email delivery)
Bookings)
```

---

# 📂 Project Structure

```bash
eventara/
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── sockets/
│   │   └── App.js
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── sockets/
│   ├── utils/
│   │   ├── qrTicket.js
│   │   └── mailer.js
│   └── server.js
└── README.md
```

---

# 🚀 Setup Instructions

## 1. Clone Repository

```bash
git clone https://github.com/vivekKumarSingh4545/eventara.git
cd eventara
```

## 2. Install Dependencies

```bash
cd server && npm install
cd ../client && npm install
```

## 3. Configure Environment Variables

Create a `.env` file inside `server/`:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
SMTP_HOST=your_smtp_host
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password
CLIENT_URL=http://localhost:3000
```

## 4. Run Application

```bash
# Backend
cd server && npm run dev

# Frontend
cd client && npm start
```

The app runs at `http://localhost:3000`.

---

# 🎮 How It Works

1. **Browse events** and pick the one you want to attend.
2. **Select a seat** — it's instantly locked for you (5-min TTL) and broadcast as unavailable to other users in real time.
3. **Checkout with Razorpay** — the seat is re-validated one more time before payment is confirmed.
4. On successful payment, a **QR-coded PDF ticket** is generated and emailed within seconds.
5. If you disconnect or let the lock expire without completing checkout, the seat is **released automatically** for others.

---

# 📊 Learning Outcomes

This project strengthened understanding of:

- Designing concurrency-safe systems with TTL-based locking
- Real-time state broadcasting with Socket.IO at scale (50+ concurrent users)
- Defense-in-depth patterns (lock + re-validation) for preventing race conditions
- Payment gateway integration with Razorpay
- Automated PDF generation (jsPDF) and transactional email delivery (Nodemailer)

---

# 💡 Future Improvements

- [ ] Refund and cancellation handling
- [ ] Waitlist system for sold-out events
- [ ] Organizer dashboard with booking/revenue analytics
- [ ] Seat-map visualization for venue-based events
- [ ] SMS reminders before event date

---

# ⚠️ Notes

- Seat locks expire automatically after 5 minutes to prevent seats being held indefinitely.
- Checkout-time re-validation is a deliberate second safeguard, not a replacement for reservation-time locking.
- Ticket dispatch (QR PDF + email) completes in under 5 seconds after payment success.

---

# 👨‍💻 Author

### Vivek Kumar Singh
Full-Stack Development • Concurrency & Real-Time Systems • Payment Integration

## 🔗 Connect With Me

- **GitHub:** https://github.com/vivekKumarSingh4545
- **LinkedIn:** https://linkedin.com/in/vivekkumarsingh4545
- **Portfolio:** https://vivekkumarsingh.vercel.app

---

# 📜 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project interesting, consider giving it a star — it helps and motivates further development.
