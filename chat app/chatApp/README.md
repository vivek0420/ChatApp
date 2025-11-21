# chatApp Overview

A real-time chat application. (react-Js)

![Screenshot from 2022-09-07 16-27-25](https://user-images.githubusercontent.com/66206865/188901222-8eefabe5-8ca2-4305-aeb3-3afa37b304b3.png)

![Screenshot from 2022-09-07 17-11-16](https://user-images.githubusercontent.com/66206865/188900580-01d0d3ca-b242-4f48-99cf-96edeeb5f1db.png)

GIFs are added at end

Overview

This project is a real-time chat application built with a modern full-stack architecture. It features user authentication, dynamic chat rooms, profile customization, and seamless WebSocket communication.

Tech Stack

Frontend: React, TailwindCSS

Backend: Node.js (Express)

Database: MongoDB

Authentication: Firebase Auth

Real-time Communication: Socket.io

Additional Services: DiceBear API for avatars

Key Features

Secure user authentication using Firebase

Profile management with customizable avatar and display name

Auto-generated avatar options

Create and join chat rooms

Online presence indicators

Real-time messaging powered by Socket.io

Emoji picker integration

Optional dark mode for improved UX

Search capabilities throughout the app

Local Development Setup
1. Clone Repository
git clone <repository-url>

2. Install Frontend & Backend Dependencies
cd frontend && npm install
cd ../server && npm install

3. Firebase Setup

Open Firebase Console

Create or select a project

Navigate to Project Settings → Service Accounts

Generate a private key

Save it as serviceAccountKey.json

Place it in server/config/

4. Configure Environment Variables

In frontend/.env, add Firebase config values

In root/.env, provide:

PORT=your-port

MONGO_URI=your-mongo-connection-string

5. Run the Application
cd server && npm run start
cd ../frontend && npm start

Designed and managed by Vivek Raj ✨👨‍💻

## GIFs

![chrome-capture-2022-8-7](https://user-images.githubusercontent.com/66206865/188901119-65a05b65-3c76-4c3f-92c5-042d061df8e1.gif)

![chrome-capture-2022-8-7 (1)](https://user-images.githubusercontent.com/66206865/188900841-2dfe91c2-eb78-4f70-a013-babe0124ee68.gif)

![chrome-capture-2022-8-7 (2)](https://user-images.githubusercontent.com/66206865/188900662-a120aef4-ced1-442b-98dd-ab90b4cea7b5.gif)

