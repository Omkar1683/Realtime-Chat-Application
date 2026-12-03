<div align="center">

# 🌐 VConnect

**Connect, Chat, and Practice Languages Worldwide in Real Time**

A full-stack MERN language exchange platform featuring JWT authentication, user onboarding, friend discovery & requests, real-time messaging via Stream Chat, and 1-on-1 video calling via Stream Video.

[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![DaisyUI](https://img.shields.io/badge/DaisyUI-5A0EF8?style=for-the-badge&logo=daisyui&logoColor=white)](https://daisyui.com/)
[![Stream](https://img.shields.io/badge/Stream_Chat_%26_Video-005FFF?style=for-the-badge&logo=stream&logoColor=white)](https://getstream.io/)
[![License: ISC](https://img.shields.io/badge/License-ISC-green?style=for-the-badge)](https://opensource.org/licenses/ISC)

[GitHub Repository](https://github.com/Omkar1683/Realtime-Chat-Application) · [Report Bug](https://github.com/Omkar1683/Realtime-Chat-Application/issues) · [Request Feature](https://github.com/Omkar1683/Realtime-Chat-Application/issues)

</div>

---

## 📸 Screenshots & Preview

### Hero Preview

![VConnect Dashboard Hero Preview](screenshots/hero-dashboard.png)
*VConnect main dashboard showing the sidebar navigation, Your Friends section, and Meet New Learners discovery.*

### Application Gallery

| View | Preview |
|---|---|
| **Login & Sign Up** | ![Login and Signup](screenshots/auth-login-signup.png)<br>*JWT-authenticated sign-in and registration pages with split illustration layout.* |
| **User Onboarding & Profile** | ![Onboarding Profile](screenshots/onboarding-profile.png)<br>*Profile setup for bio, native/learning languages, location, and DiceBear avatar generation.* |
| **Discover Language Partners** | ![Discover Users](screenshots/discover-users.png)<br>*Onboarded partner recommendations with language badges and friend request status.* |
| **Friend Requests & Notifications** | ![Notifications](screenshots/notifications.png)<br>*Incoming friend requests and newly accepted connection notifications.* |
| **Theme Switcher & Responsive UI** | ![Themes and Responsive UI](screenshots/themes-responsive.png)<br>*32 DaisyUI themes persisted via Zustand across a responsive sidebar layout.* |

> **Optional to add later:** Accept a friend request between two accounts to capture `screenshots/realtime-chat.png` and `screenshots/video-call.png` and add them to the gallery above.

---

## ✨ Features

- **JWT Authentication with HTTP-Only Cookies:** Secure registration, login, logout, and session verification (`GET /api/auth/me`) using `jsonwebtoken`, `cookie-parser`, and `bcryptjs` password hashing.
- **User Onboarding & Language Profiles:** Dedicated onboarding flow (`/onboarding`) where users set their full name, bio, native language, learning language, location, and avatar (including random DiceBear `avataaars` generation), synced automatically to Stream.
- **Language Partner Discovery:** Recommends onboarded users who are not yet in the current user's friends list (`GET /api/users`).
- **Friend Request & Connection System:** Prevents self-requests and duplicate requests, supports sending and accepting requests (`FriendRequest` model), and tracks both incoming and outgoing pending requests.
- **Notifications View:** Displays pending incoming friend requests with one-click acceptance and a feed of accepted outgoing connections.
- **Real-Time Messaging:** Powered by Stream Chat (`stream-chat` + `stream-chat-react`) using deterministic 1-on-1 channel IDs and server-issued Stream tokens (`GET /api/chat/token`).
- **Integrated Video Calling:** Launch a 1-on-1 video call directly from any chat window; shares a joinable `/call/:id` link into the conversation and connects via `@stream-io/video-react-sdk`.
- **Responsive UI & Multi-Theme Support:** Built with Tailwind CSS and DaisyUI, featuring a collapsible/responsive sidebar layout and 32 selectable themes persisted in Zustand.

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| **React 19 + Vite 7** | Component-based UI and fast development/production bundling |
| **React Router v7** | Client-side routing with auth and onboarding route guards |
| **TanStack React Query v5** | Server-state fetching, caching, and mutation invalidation |
| **Zustand** | Lightweight global state for persisted UI theme selection |
| **Axios** | HTTP client configured with `withCredentials: true` for cookie auth |
| **Stream Chat React & Stream Video React SDK** | Pre-built real-time messaging UI and WebRTC video call components |
| **Tailwind CSS + DaisyUI** | Utility-first styling, responsive layout, and 32 built-in themes |
| **Lucide React & React Hot Toast** | Crisp iconography and toast feedback notifications |

### Backend
| Technology | Purpose |
|---|---|
| **Node.js + Express 4** | RESTful API server and static frontend serving in production |
| **dotenv & cors** | Environment variable loading and cross-origin credential handling |
| **cookie-parser** | Parsing HTTP-only JWT cookies on incoming requests |

### Database
| Technology | Purpose |
|---|---|
| **MongoDB + Mongoose 8** | Document database and schema/ODM modeling (`User`, `FriendRequest`) |

### Authentication
| Technology | Purpose |
|---|---|
| **JSON Web Tokens (`jsonwebtoken`)** | Stateless 7-day auth tokens stored in `httpOnly`, `sameSite: strict` cookies |
| **bcryptjs** | Salted password hashing via Mongoose pre-save hook |

### Real-Time Communication
| Technology | Purpose |
|---|---|
| **Stream Chat (`stream-chat`)** | Server-side user upserts (`upsertStreamUser`) and token generation (`createToken`) |
| **Stream Video (`@stream-io/video-react-sdk`)** | Real-time audio/video call rooms and call controls |

### Deployment & DevOps
| Technology | Purpose |
|---|---|
| **Root NPM Scripts + Express Static Serving** | Unified `npm run build` and `npm start` serving `frontend/dist` in `production` mode |
| **Nodemon & ESLint** | Hot-reloading backend development server and frontend code linting |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph Client ["Frontend (React 19 + Vite)"]
        UI["Pages & Components\n(Home, Chat, Call, Notifications)"]
        RQ["TanStack Query + Axios\n(withCredentials: true)"]
        StreamSDK["Stream Chat & Video SDKs"]
    end

    subgraph Server ["Backend (Node.js + Express)"]
        AuthMW["protectRoute Middleware\n(JWT Cookie Verification)"]
        AuthCtrl["auth.controller.js"]
        UserCtrl["user.controller.js"]
        ChatCtrl["chat.controller.js"]
        StreamLib["stream.js\n(upsertStreamUser / createToken)"]
    end

    subgraph Data ["External & Data Services"]
        Mongo[("MongoDB\n(User, FriendRequest)")]
        StreamCloud["Stream.io Cloud\n(Messaging & Video SFU)"]
    end

    UI --> RQ
    RQ -- "REST API (/api/* + JWT Cookie)" --> AuthMW
    AuthMW --> AuthCtrl
    AuthMW --> UserCtrl
    AuthMW --> ChatCtrl
    AuthCtrl --> Mongo
    UserCtrl --> Mongo
    AuthCtrl --> StreamLib
    ChatCtrl --> StreamLib
    StreamLib -- "Server API Key + Secret" --> StreamCloud
    UI --> StreamSDK
    StreamSDK -- "User Token + Real-time WS/WebRTC" --> StreamCloud
```

---

## 🔄 Application Workflow

1. **Registration, Login & Onboarding:**
   - A user signs up (`POST /api/auth/signup`) or logs in (`POST /api/auth/login`). The backend validates credentials, creates/upserts the user in Stream on signup, and sets a 7-day `httpOnly` `jwt` cookie.
   - `App.jsx` checks `GET /api/auth/me`. Authenticated users with `isOnboarded: false` are routed to `/onboarding` to complete their language profile (`POST /api/auth/onboarding`).
2. **User Discovery:**
   - Once onboarded, the user lands on `/` (`HomePage`), which fetches `GET /api/users` to display onboarded learners excluding the current user and existing friends.
3. **Friend Requests & Notifications:**
   - Clicking **Send Friend Request** calls `POST /api/users/friend-request/:id`, creating a `pending` `FriendRequest` document.
   - Recipients view incoming requests on `/notifications` (`GET /api/users/friend-requests`) and accept via `PUT /api/users/friend-request/:id/accept`, which updates the request to `accepted` and adds each user to the other's `friends` array.
4. **Opening a Chat:**
   - Selecting **Message** on a friend card navigates to `/chat/:id`. `ChatPage` fetches a signed Stream token from `GET /api/chat/token`, connects the `StreamChat` client, and opens a deterministic `messaging` channel (`[authUser._id, targetUserId].sort().join("-")`).
5. **Starting a Video Call:**
   - Clicking the video call button inside `ChatPage` posts a `/call/${channel.id}` link into the active chat channel. Either participant can open `/call/:id` (`CallPage`), which initializes `StreamVideoClient` with the same Stream token and joins the `default` call room.

---

## 🗄️ Database Design

```mermaid
erDiagram
    USER {
        ObjectId _id PK
        String fullName
        String email UK
        String password
        String bio
        String profilePic
        String nativeLanguage
        String learningLanguage
        String location
        Boolean isOnboarded
        ObjectId[] friends FK
        Date createdAt
        Date updatedAt
    }

    FRIEND_REQUEST {
        ObjectId _id PK
        ObjectId sender FK
        ObjectId recipient FK
        String status "pending | accepted"
        Date createdAt
        Date updatedAt
    }

    USER ||--o{ FRIEND_REQUEST : "sends (sender)"
    USER ||--o{ FRIEND_REQUEST : "receives (recipient)"
    USER }o--o{ USER : "friends"
```

- **`User` (`backend/src/models/User.js`):** Stores account credentials (hashed via `bcryptjs` pre-save hook), onboarding status (`isOnboarded`), language profile (`nativeLanguage`, `learningLanguage`, `bio`, `location`, `profilePic`), and an array of `User` ObjectId references (`friends`).
- **`FriendRequest` (`backend/src/models/FriendRequest.js`):** Tracks friend requests between `sender` and `recipient` (`User` references) with `status` constrained to `"pending"` or `"accepted"` and automatic timestamps.

---

## 🔌 API Endpoints

### Auth (`/api/auth`)
| Method | Endpoint | Purpose | Auth Required |
|---|---|---|---|
| `POST` | `/api/auth/signup` | Register a new user, upsert Stream user, and set JWT cookie | Public |
| `POST` | `/api/auth/login` | Authenticate user credentials and set JWT cookie | Public |
| `POST` | `/api/auth/logout` | Clear the `jwt` authentication cookie | Public |
| `POST` | `/api/auth/onboarding` | Complete user profile, mark `isOnboarded: true`, and update Stream user | Protected (JWT Cookie) |
| `GET` | `/api/auth/me` | Return the currently authenticated user profile | Protected (JWT Cookie) |

### Users (`/api/users`)
| Method | Endpoint | Purpose | Auth Required |
|---|---|---|---|
| `GET` | `/api/users/` | Get recommended onboarded users (excluding self and friends) | Protected (JWT Cookie) |
| `GET` | `/api/users/friends` | Get the current user's populated friends list | Protected (JWT Cookie) |
| `POST` | `/api/users/friend-request/:id` | Send a friend request to another user | Protected (JWT Cookie) |
| `PUT` | `/api/users/friend-request/:id/accept` | Accept an incoming friend request and link both users as friends | Protected (JWT Cookie) |
| `GET` | `/api/users/friend-requests` | Get incoming `pending` requests and outgoing `accepted` notifications | Protected (JWT Cookie) |
| `GET` | `/api/users/outgoing-friend-requests` | Get outgoing `pending` friend requests sent by the current user | Protected (JWT Cookie) |

### Chat (`/api/chat`)
| Method | Endpoint | Purpose | Auth Required |
|---|---|---|---|
| `GET` | `/api/chat/token` | Generate a Stream user token for Chat and Video SDK authentication | Protected (JWT Cookie) |

---

## ⚙️ Environment Variables & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Omkar1683/Realtime-Chat-Application.git
cd Realtime-Chat-Application
```

### 2. Configure Environment Variables

Create `backend/.env`:
```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret_key
STEAM_API_KEY=your_stream_api_key
STEAM_API_SECRET=your_stream_api_secret
NODE_ENV=development
```
> **Note:** `backend/src/lib/stream.js` reads `STEAM_API_KEY` and `STEAM_API_SECRET` verbatim. Keep those exact variable names in `backend/.env`.

Create `frontend/.env`:
```env
VITE_STREAM_API_KEY=your_stream_api_key
```

### 3. Run Locally (Development)

**Backend:**
```bash
cd backend
npm install
npm run dev
```

**Frontend** (in a separate terminal):
```bash
cd frontend
npm install
npm run dev
```
- Frontend runs at `http://localhost:5173`
- Backend runs at `http://localhost:5001`

### 4. Build & Run in Production
From the repository root (with `NODE_ENV=production` in `backend/.env`):
```bash
npm run build
npm start
```
The Express server serves the compiled static bundle from `frontend/dist`.

---

## 📁 Project Structure

```text
VConnect/
├── backend/
│   ├── src/
│   │   ├── controllers/        # auth.controller.js, user.controller.js, chat.controller.js
│   │   ├── lib/                # db.js (MongoDB), stream.js (StreamChat client)
│   │   ├── middleware/         # auth.middleware.js (protectRoute)
│   │   ├── models/             # User.js, FriendRequest.js
│   │   ├── routes/             # auth.route.js, user.route.js, chat.route.js
│   │   └── server.js           # Express app, CORS, static serving
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/         # Layout, Sidebar, Navbar, FriendCard, CallButton, ThemeSelector, etc.
│   │   ├── constants/          # Languages and DaisyUI theme definitions
│   │   ├── hooks/              # useAuthUser, useLogin, useLogout
│   │   ├── lib/                # axios.js, api.js, utils.js
│   │   ├── pages/              # HomePage, LoginPage, SignUpPage, OnboardingPage, ChatPage, CallPage, NotificationsPage
│   │   ├── store/              # useThemeStore.js (Zustand)
│   │   ├── App.jsx             # Route configuration & auth/onboarding guards
│   │   └── main.jsx            # React & TanStack Query provider setup
│   └── package.json
├── screenshots/                # Add project screenshots here
├── package.json                # Root build & start scripts
└── README.md
```

---

## 📄 License

Licensed under the **ISC License**.
