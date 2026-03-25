# ♞ MChess

A modern, full-featured chess web app built with React + Vite, Firebase, chess.js, and react-chessboard.

## ✨ Features

- 🔐 **Auth** — Email/password + Google sign-in, email verification, username setup
- 🌐 **Online Matchmaking** — Real-time Firebase matchmaking with 9 time controls
- 👥 **Play a Friend** — Shareable game links
- 🤖 **Play vs Computer** — 4 difficulty levels with minimax + alpha-beta pruning AI
- 🤝 **Pass & Play** — Two players on one device
- ⏱ **Chess Clocks** — Full timer support with increment
- 📱 **Mobile-first** — Responsive design, works great on phones

---

## 🚀 Quick Start

### 1. Clone and install

```bash
git clone <repo>
cd mchess
npm install
```

### 2. Set up Firebase

#### Create a Firebase project

1. Go to [https://console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Add project"** → name it `mchess` (or anything you like)
3. Disable Google Analytics if you want (optional)
4. Click **Create project**

#### Enable Authentication

1. In Firebase Console → **Authentication** → **Get started**
2. Enable **Email/Password** provider
3. Enable **Google** provider
4. In Google provider settings, add your **authorized domain** (e.g. `localhost`)

#### Enable Firestore

1. Firebase Console → **Firestore Database** → **Create database**
2. Start in **test mode** (you'll add rules later)
3. Choose a region (e.g. `us-east1`)

#### Get your config

1. Firebase Console → **Project Settings** (gear icon) → **Your apps**
2. Click **"Add app"** → Web (`</>`)
3. Register the app (nickname: `mchess-web`)
4. Copy the `firebaseConfig` object values

### 3. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in your Firebase values:

```env
VITE_FIREBASE_API_KEY=AIza...
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123:web:abc
```

### 4. Deploy Firestore security rules

Install Firebase CLI if you haven't:

```bash
npm install -g firebase-tools
firebase login
firebase init firestore   # select your project
```

Then deploy:

```bash
firebase deploy --only firestore:rules
```

Or paste the contents of `firestore.rules` into:
**Firebase Console → Firestore → Rules** and publish.

### 5. Run the app

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

---

## 🗂 Project Structure

```
mchess/
├── public/
│   └── knight.svg              # Favicon
├── src/
│   ├── pages/
│   │   ├── AuthPage.jsx        # Login / signup / email verify
│   │   ├── UsernameSetupPage.jsx  # First-login username
│   │   ├── HomePage.jsx        # Main menu
│   │   ├── MatchmakingPage.jsx # Online matchmaking waiting room
│   │   ├── GamePage.jsx        # Chess game (online/computer/local)
│   │   └── FriendGamePage.jsx  # Join via friend link
│   ├── components/
│   │   ├── TopBar.jsx          # App header
│   │   ├── Sidebar.jsx         # Slide-out menu
│   │   ├── Timer.jsx           # Chess clock display
│   │   └── LoadingSpinner.jsx  # Loading states
│   ├── context/
│   │   └── AuthContext.jsx     # Global auth state
│   ├── utils/
│   │   ├── chessEngine.js      # Minimax AI engine
│   │   └── matchmaking.js      # Firebase matchmaking logic
│   ├── firebase.js             # Firebase init
│   ├── App.jsx                 # Router + route guards
│   ├── main.jsx                # Entry point
│   └── index.css               # Tailwind + global styles
├── .env.example                # Env var template
├── firestore.rules             # Security rules
├── tailwind.config.js
├── vite.config.js
└── package.json
```

---

## 🔧 Firestore Collections

| Collection | Purpose |
|---|---|
| `users/{uid}` | User profile (username, rating, stats) |
| `matchmaking_queue/{docId}` | Players waiting for a match |
| `games/{gameId}` | Game rooms (fen, timers, players, status) |

---

## 🎮 Game Modes

| Mode | Description |
|---|---|
| **Online** | Matched with random opponent via Firebase |
| **Play a Friend** | Share a link, join same game room |
| **Pass & Play** | Both players on same device |
| **vs Computer** | AI using minimax with alpha-beta pruning |

### AI Difficulty Levels

| Level | Depth | Description |
|---|---|---|
| Easy | 1 | Random moves 50% of the time |
| Medium | 2 | Basic positional play |
| Hard | 3 | Strong tactical play |
| Expert | 4 | Deep calculation |

---

## 🚀 Deploy to Production

```bash
npm run build
```

Then deploy the `dist/` folder to:
- **Firebase Hosting**: `firebase deploy --only hosting`
- **Vercel**: `vercel --prod`
- **Netlify**: drag and drop `dist/` folder

Remember to add your production domain to Firebase Auth's **Authorized Domains**.

---

## 📦 Tech Stack

| Tech | Version | Purpose |
|---|---|---|
| React | 18 | UI framework |
| Vite | 5 | Build tool |
| Tailwind CSS | 3 | Styling |
| Firebase | 10 | Auth + Database |
| chess.js | 1.0 | Chess logic/rules |
| react-chessboard | 4 | Board UI |
| react-router-dom | 6 | Routing |
| uuid | 9 | Game ID generation |
