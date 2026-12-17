# Dardesh: real-time chat app

A full-stack chat app with accounts, avatars, a community room and private messages.

![Community room](screenshots/preview-1.jpg)

## Features

- Sign up and sign in, with hashed passwords and JWT
- Choose an avatar and a personal quote
- **Social Community** room shared by all users
- Private one-to-one conversations
- Messages arrive instantly through Socket.IO
- Online indicator, unread marker, emoji picker and message sounds

## How to use

1. Create an account, then pick an avatar and write a quote
2. Open **Social Community** to talk to everyone
3. Click a name under **People** to start a private conversation
4. Click your profile picture to edit your profile or log out

## Run it locally

Requires Node.js 18 or newer and a MongoDB database.

1. Clone the project:
   ```bash
   git clone https://github.com/Mtma2004/chat.git
   cd chat
   ```
2. Put your own values in `.env`:
   ```env
   PORT=3000
   JWT_SECRET_KEY=your-own-long-random-string
   ```
3. Set `url` in `BackEnd/DB/conection.js` to your own MongoDB connection string.
4. In `FrontEnd/src/js`, replace `https://dardesh2.onrender.com` with `http://localhost:3000`.
5. Build and start:
   ```bash
   npm run build
   npm start
   ```

Then open http://localhost:3000.

## Project structure

| Path | Contents |
|---|---|
| `BackEnd/index.js` | REST API: accounts, conversations, messages |
| `BackEnd/socket.js` | Real-time events |
| `BackEnd/modules/` | MongoDB models |
| `FrontEnd/src/js/` | React app |

## Built with

React 18, React Router, Express, Socket.IO, MongoDB with Mongoose, JWT, bcrypt

## Screenshots

**Private conversation**

![Private conversation](screenshots/preview-2.jpg)

**Choosing an avatar**

![Choosing an avatar](screenshots/preview-3.jpg)

**Sign up**

![Sign up](screenshots/preview-4.jpg)
