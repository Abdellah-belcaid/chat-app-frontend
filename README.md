# Chat App: Frontend

React client for a real-time chat: sign up, pick a conversation and exchange messages instantly over **STOMP/WebSocket**.
The API lives in [chat-app-backend](https://github.com/Abdellah-belcaid/chat-app-backend).

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![STOMP](https://img.shields.io/badge/STOMP-WebSocket-010101?style=flat-square)

## Features

- Sign up and log in, with a profile page and avatars
- Conversation list and chat view with live messages
- Real-time delivery through `@stomp/stompjs`
- State managed with Redux (thunk, reselect), animations with Framer Motion

## Run locally

Requirements: Node.js and the [back-end](https://github.com/Abdellah-belcaid/chat-app-backend) running on `http://localhost:8080`.

```bash
npm install
npm start      # http://localhost:3000
```

The app calls the REST API at `http://localhost:8080/api/v1/...` and connects to `ws://localhost:8080/ws`.

## Project structure

```
src
├── app         root component
├── components  chat, message and shared UI components
├── pages       screens
├── redux       store, actions and reducers
├── routes      routing
├── services    API and WebSocket clients
└── styles      Tailwind setup and global styles
```
