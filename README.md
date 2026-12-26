
# Vendr

A smart campus vending platform. Students can find nearby vending machines, check stock in real time, pay online and request items that have run out.

**Live demo:** https://parallex-eight.vercel.app
- [Demo video](https://drive.google.com/file/d/1kAfK4N5LkcBTmLt4f9bVB-TqhRZRF2M5/view?usp=sharing)
- [Ideation documents](https://drive.google.com/drive/folders/1JdpVYh9BIC3oNsiz-77BEzYynTnz2Ypj?usp=sharing)

## Problem

Students often walk to a vending machine only to find that the item they want is out of stock, and vendors have no clear picture of what is in demand.

## Features

- Machines sorted by distance, using browser geolocation with an IP-based fallback
- Product search across all machines
- Live stock updates over WebSockets
- Checkout with Razorpay in test mode, with a demo fallback when no keys are set
- Requests for out-of-stock items
- Purchase history and total spend
- A simulated offline sale, standing in for the machine hardware

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React, Vite, React Router, Axios |
| Backend | FastAPI, SQLAlchemy, WebSockets |
| Database | PostgreSQL |
| Payments | Razorpay (test mode) |
| Hosting | Vercel (frontend), Render (backend) |

## How it works

1. The React app loads machines and products from the FastAPI backend.
2. A purchase creates an order, confirms the payment and reduces the stock.
3. The backend broadcasts the change to every open dashboard over a WebSocket.
4. Item requests are stored and marked fulfilled when the product is restocked.

## Run locally

### Backend

```bash
cd smart-vending/backend
pip install -r requirements.txt websockets
```

Create a `.env` file in this folder:

```
DATABASE_URL=postgresql://user:password@localhost:5432/vendr
SECRET_KEY=your_random_secret
# Optional. Without these, checkout runs in demo mode.
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
```

Leave the two Razorpay lines out entirely if you do not have keys.

```bash
uvicorn main:app --reload
```

To load sample machines and products, run `user_seed.sql` on your database. It clears the existing machine data first.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The app points to the hosted backend by default. For local development, change the API URL in `src/services/api.js` and the WebSocket URL in `src/pages/Dashboard.jsx`.

## Status

This is a hackathon prototype. Payments are in test mode, and the hardware sync is simulated.
