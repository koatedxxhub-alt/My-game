# Flipwin - Productive Gambling Coin Flip Game

Flipwin is a fast-paced, real-time betting platform built with Node.js, React, and Socket.io. The game spins a coin every 60 seconds. To maintain platform sustainability, the outcome is dynamically calculated to stop on the side with the lower total bet volume.

## Features
- **Rigged Game Engine**: Automatic result calculation every 60 seconds (stops on the side with less money).
- **Payment Integration**: Seamless deposits and withdrawals via Paystack.
- **Real-Time Updates**: Socket.io clock and animation synchronization.
- **Premium UI**: Navy blue theme with cherry-red accents.
- **Secure Auth**: JWT-based authentication for users.

## Prerequisites
- **Node.js**: v16 or higher
- **MongoDB**: A running instance (local or Atlas)
- **Paystack**: API keys (Secret and Public)

## Installation

1. Clone the repository and install dependencies in the root:
    `npm install`

2. Set up environment variables:
    - Copy `.env.example` to `.env`
    - Fill in `MONGODB_URI`, `JWT_SECRET`, `PAYSTACK_SECRET_KEY`, and `PAYSTACK_PUBLIC_KEY`.

3. Install frontend dependencies:
    `cd client && npm install`

4. Set your Paystack Public Key in `client/src/App.jsx` (line 78).

## How to Run
1. Start the backend and frontend concurrently:
    `npm run dev`

2. The application will be available at:
    - Frontend: `http://localhost:3000`
    - Backend API: `http://localhost:5000`

## Gameplay Logic
- Users join and log in/register.
- Deposit funds using the Paystack button.
- Choose "Heads" or "Tails" and enter amount.
- Betting closes 5 seconds before the countdown ends.
- The coin spins and stops on the side with the **LOWER** total pool.
- Winners receive 1.95x their bet (5% platform fee).

## Project Structure
- `server/server.js`: Main entry point, socket handling, and game loop logic.
- `server/routes/payment.js`: Paystack API logic for deposits and payouts.
- `client/src/App.jsx`: Main UI and client-side web socket listeners.
- `client/src/components/Coin.jsx`: 3D CSS coin animation.
