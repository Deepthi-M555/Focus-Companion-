# 🧠 FYNIX

> **A desktop productivity companion designed to help users manage tasks, plan focused work, run structured focus sessions, track productivity, and interact through voice.**

![Electron](https://img.shields.io/badge/Electron-Desktop-47848F?logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Infrastructure-DC382D?logo=redis&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Realtime-010101?logo=socketdotio&logoColor=white)
![Python](https://img.shields.io/badge/Python-Voice%20Service-3776AB?logo=python&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-Local%20Speech--to--Text-412991)
![Docker](https://img.shields.io/badge/Docker-Infrastructure-2496ED?logo=docker&logoColor=white)
![MIT License](https://img.shields.io/badge/License-MIT-green)

---

---

## 📖 Overview

FYNIX is a full-stack desktop productivity application designed to help users plan focused work, manage tasks, run structured focus sessions, monitor productivity, and interact with the application through voice.

The application combines a modern Electron desktop client with a React interface, Node.js and Express backend, MongoDB persistence, Redis infrastructure, Socket.IO realtime communication, and a local Whisper-based voice service.

FYNIX is designed around the idea that productivity should be structured, measurable, and minimally distracting.

Whether users are planning their day, working through a focus session, reviewing productivity analytics, or responding to a voice check-in, FYNIX provides the complete workflow through a single desktop application.

---

## ✨ Features

### 🎯 Focus Management
- Structured focus sessions
- Pause, resume, and completion
- Real-time session tracking
- Focus integrity tracking

### 🔄 Session Recovery
- Detect missed sessions
- Recover interrupted sessions
- Preserve remaining task time
- Reschedule recovered sessions

### 📋 Task Management
- Create and manage tasks
- Prioritize and complete tasks
- Link tasks with focus sessions

### 📅 Smart Scheduling
- Generate daily schedules
- Organize tasks into time blocks
- Manage planned focus sessions

### 📊 Productivity Analytics
- Focus statistics
- Productivity trends
- Streak tracking
- Session analytics

### 🔐 Authentication
- User registration and login
- JWT authentication
- Protected API routes
- Persistent sessions

### ⚡ Redis Infrastructure
- Analytics caching
- Distributed locks
- Rate limiting
- Realtime state management

### 🔄 Realtime Communication
- Socket.IO integration
- Live focus events
- Session recovery events
- Realtime overlay updates

### 🎙️ Voice Interaction
- Local speech-to-text
- Voice-based check-ins
- Native text-to-speech
- Local Whisper processing

### 🖥️ Desktop Application
- Electron-based desktop app
- Focus overlay
- Desktop notifications
- Windows installer

## 🏗️ Architecture

The following diagram illustrates how FYNIX connects the Electron desktop application with the Node.js backend, MongoDB, Redis, Socket.IO, and the local Whisper voice service.

![FYNIX Architecture](assets/Architecture.png)


## 📸 Screenshots

### 🏠 Dashboard

The main dashboard provides an overview of tasks, current focus state, and productivity information.

![FYNIX Dashboard](assets/Dashboard.png)

---

### 📅 Timetable

The Timetable provides a structured view of planned tasks and scheduled focus blocks throughout the day.

![FYNIX Timetable](assets/Timetable.png)

---

### 🎯 Focus Session

The Focus Session interface provides a structured environment for completing the current task while tracking session progress.

![FYNIX Focus Session](assets/FocusSession.png)

---

### 🎙️ Voice Check-In

FYNIX provides voice-based focus check-ins during active sessions, allowing users to respond without leaving their workflow.

![FYNIX Voice Check-In](assets/Voice_Check_In.png)

---

### ⚠️ Session Missed

When a scheduled focus session is missed, FYNIX provides recovery options for handling the remaining schedule.

![FYNIX Session Missed](assets/SessionMissed.png)

---

### 🔄 Session Recovery

The Recovery interface allows users to adjust the remaining planned time and regenerate their schedule after a missed session.

![FYNIX Session Recovery](assets/Recovery.png)

---

### 📊 Analytics

Analytics provides productivity statistics, focus hours, trends, streaks, and focus integrity information.

![FYNIX Analytics](assets/Analytics.png)

---

### 🎙️ Voice Overlay

The voice overlay provides realtime focus check-ins while FYNIX is running in the background.

![FYNIX Voice Overlay](assets/Overlay.png)


## 🛠️ Tech Stack

- Electron
- React
- Vite
- Node.js
- Express
- Socket.IO
- JWT
- Mongoose
- MongoDB
- Redis
- Docker
- Python
- FastAPI
- faster-whisper
- CTranslate2
- PyInstaller
- electron-builder
- NSIs


## 📥 Download FYNIX

### 🪟 Windows

**[⬇️ Download FYNIX for Windows](https://github.com/Deepthi-M555/Focus-Companion-/releases/latest)**

Download the latest Windows installer from GitHub Releases:

`FYNIX Setup 1.0.0.exe`

> FYNIX is currently available for Windows only.

The repository may also contain the unpacked Windows build for development/testing purposes.


## 🚀 Getting Started

This section is for developers who want to clone the project, run FYNIX locally, and modify the source code.

### 1. Clone the Repository
```bash
git clone https://github.com/Deepthi-M555/Focus-Companion-.git
cd Focus-Companion-
```
### 2. Install Dependencies

Install root dependencies:

```bash
npm install
```

Install backend dependencies:

```bash
cd server
npm install
cd ..
```

Install client dependencies:

```bash
cd client
npm install
cd ..
```
### 3. Configure Environment Variables

Create:

```bash
server/.env
```

Example:

```bash
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_jwt_secret
```

```bash
OPENROUTER_API_KEY=your_api_key
OPENROUTER_MODEL=your_model
```

```bash
VOICE_SERVICE_URL=http://127.0.0.1:8001
REDIS_URL=redis://127.0.0.1:6379
```

Never commit real API keys, database credentials, JWT secrets, or environment files.

### 4. Start Redis

If the Redis container already exists:

```bash
docker start fynix-redis
```

Verify Redis:

```bash
docker exec -it fynix-redis redis-cli ping
```

Expected:

```bash
PONG
```

If Redis has not been created:

```bash
docker run -d --name fynix-redis -p 6379:6379 redis:7-alpine
```
### 5. Start the Backend
```bash
cd server
npm run dev
```

The development backend runs on:

```bash
http://localhost:5000
```
### 6. Start FYNIX

Open another terminal from the project root:

```bash
npm run electron
```

Electron launches the FYNIX desktop application.

### 7. Voice Service

The development voice service runs locally on:

```bash
http://127.0.0.1:8001
```

Health endpoint:

```bash
http://127.0.0.1:8001/health
```

The packaged Windows application automatically starts its bundled voice service.


## 💡 Usage
- Launch FYNIX.
- Login or create an account.
- Review tasks on the Dashboard.
- Create or review your schedule.
- Start a Focus session.
- Work on the current task.
- Minimize FYNIX when required.
- Respond to voice check-ins.
- Complete the focus session.
- Review productivity information in Analytics.
- Reopen FYNIX later without unnecessarily signing in again.

## 📦 Build a Windows Release

From the project root:

```bash
npm run dist
```

The build process performs:

```text
React production build
        ↓
Electron packaging
        ↓
Voice-service packaging
        ↓
Windows NSIS installer

```
The generated installer is placed inside:

```bash
release/
```

For normal users, distribute:

```bash
FYNIX Setup 1.0.0.exe
```

Do not distribute:

```bash
release/win-unpacked/
```

## 🧪 End-to-End Testing

Before publishing a release, verify the complete application flow:

1. Close current FYNIX
1. Run FYNIX Setup
1. Install
1. Launch installed FYNIX
1. Login
1. Verify Dashboard
1. Start Focus
1. Minimize / background
1. Wait for voice overlay
1. Speak
1. Verify transcript
1. Complete focus session
1. Test no-response → snooze
1. Open Analytics
1. Close FYNIX
1. Reopen FYNIX
1. Confirm still logged in

## ⚠️ Limitations
Windows is currently the primary supported desktop platform.
The packaged Whisper model increases the application size.
Voice processing depends on the local packaged voice service.
AI functionality depends on the configured external AI provider and its usage limits.
Online functionality depends on the deployed backend and database infrastructure.
Automatic desktop updates are not currently included.


## 🚀 Future Improvements

Planned improvements for FYNIX include:

- Automatic desktop updates
- Improved offline support
- More configurable focus and recovery workflows
- Enhanced voice interaction
- Advanced productivity insights
- Automated end-to-end testing
- CI/CD-based release automation
- Secure refresh-token authentication


## 🤝 Contributing

Contributions, suggestions, bug reports, and feature requests are welcome.

Feel free to fork the repository and submit a pull request.

### Contributing Workflow

If you want to contribute code to FYNIX:

- Fork the repository on GitHub.
- Clone your fork.
- Follow the Getting Started section above to configure the project.
- Create a feature branch.
- Make your changes.
- Test your changes.
- Commit your changes.
- Push your branch.
Open a Pull Request.

Create a feature branch:

```bash
git checkout -b feature/your-feature
```

Check your changes:

```bash
git status
git diff --stat
```

Commit your changes:

```bash
git add .
git commit -m "feat: describe your change"
```

Push your branch:

```bash
git push origin feature/your-feature
```

Then open a Pull Request on GitHub.

Please do not commit:

```bash
.env
client/.env
server/.env
voice-service/.env
```

```bash
node_modules/
venv/
```

```bash
voice-service/models/
```

```bash
client/dist/
dist/
build/
release/
```

```bash
API keys
JWT secrets
Database credentials
```

Contributors normally submit Pull Requests. Publishing an official FYNIX GitHub Release is a maintainer/release-owner responsibility.


## 📄 License

This project is licensed under the MIT License.

See the LICENSE file for details.


## 👩‍💻 Author

Deepthi M

GitHub: https://github.com/Deepthi-M555

Creator, Developer & Maintainer of FYNIX.

Feel free to connect, raise issues, suggest improvements, or contribute to the project.
