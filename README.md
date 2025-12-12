# CareConnect

**One shared workspace where families, caregivers and the person receiving care coordinate tasks,
medications, vitals, documents and chat, in real time.**

![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio&logoColor=white)
![Firebase Auth](https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase&logoColor=black)
![AWS S3](https://img.shields.io/badge/AWS-S3-FF9900?logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

**Author:** [Suraj Gangwani](https://github.com/SurajGangwani0711), sole creator · Fall 2025

---

## Contents

- [Why CareConnect](#why-careconnect)
- [Features](#features)
- [Architecture](#architecture)
- [Roles and permissions](#roles-and-permissions)
- [Panic alert](#panic-alert)
- [Tasks, reminders and background jobs](#tasks-reminders-and-background-jobs)
- [Data model](#data-model)
- [API reference](#api-reference)
- [Real-time events](#real-time-events)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Tech stack](#tech-stack)
- [Known limitations and roadmap](#known-limitations-and-roadmap)

## Why CareConnect

Caring for a family member usually means a group chat, a paper medication list and nobody sure who
did what. CareConnect puts the whole circle of care into one family group:

| | |
|---|---|
| **Who uses it** | Family members, paid caregivers and the person receiving care, together in one family group |
| **What it replaces** | Scattered group chats, paper medication lists, sticky-note reminders, emailed documents |
| **What it adds** | Shared tasks with reminders, medication supply tracking, vitals trends, a panic button, live chat |

## Features

**Family groups and membership**
- Create a group, invite members by email, and set its time zone and public or private visibility.
- Membership requests can be accepted or rejected. Each member is *active*, *pending* or *removed*.
- Caregiver and care-recipient onboarding flows collect skills, certifications, availability,
  conditions and emergency contacts.

**Tasks and calendar**
- Tasks of type *task*, *medication*, *event* or *note*, assigned to members, with due times in the
  group's time zone.
- Daily, weekly or monthly repeat rules, a calendar view (react-big-calendar), filters and search.
- Complete, un-complete and reassign. Overdue tasks are marked *missed* automatically.

**Medicine cabinet**
- Dosage, frequency (daily, weekly, as needed), times per day, instructions and notes.
- Recording a dose decrements the supply count, and refill dates are tracked.

**Vitals**
- Blood pressure, heart rate, weight, glucose and temperature, with history and latest-reading
  endpoints and trend charts (Recharts).

**Chat**
- One room per family group over Socket.IO: typing indicators, read receipts
  (*sent → delivered → read*), unread counts, message search, edit and delete.
- Group statistics, including top contributors by message count.

**Documents**
- Uploads go to AWS S3 and are served through expiring pre-signed URLs. They can be attached to tasks.

**Notifications**
- In-app notification centre with join requests (accept or reject), read and unread state, and
  expiry with automatic cleanup.

**Accounts**
- Email and password with JWT access and refresh tokens, or Google sign-in through Firebase Auth.
- Email verification, password reset and profile editing. Deleting an account hands each group it
  owns to the next admin or family member, or removes the group with its data.

## Architecture

```mermaid
flowchart LR
    subgraph Client["Browser: React 19 + Vite"]
        UI["Pages and components<br/>Tailwind, Framer Motion"]
        AX["Axios API client<br/>Bearer token"]
        SK["Socket.IO client"]
        FB["Firebase Auth SDK<br/>Google sign-in"]
    end

    subgraph Server["Node.js: Express 5 API"]
        R["REST routes /api/*"]
        MW["requireAuth<br/>JWT or Firebase ID token"]
        C["Controllers (data/)"]
        IO["Socket.IO server<br/>rooms group:id, user:id"]
        CR["node-cron jobs"]
    end

    DB[("MongoDB<br/>Mongoose models")]
    RD[("Redis")]
    S3[("AWS S3<br/>documents")]
    ML["Email<br/>Resend / SMTP"]
    FA["Firebase Admin SDK"]

    UI --> AX --> R --> MW --> C
    UI --> SK <--> IO
    FB -. "ID token" .-> AX
    MW -. "verify ID token" .-> FA
    C --> DB
    C --> S3
    C --> ML
    C -- "io.to(room).emit" --> IO
    CR --> C
    Server -. "connected at start-up,<br/>reserved for caching" .-> RD
```

The backend is a single Express 5 service that serves both the REST API and the Socket.IO server
on the same HTTP server. Controllers can push live updates through `app.get("io")`. Background jobs
run in-process with `node-cron`. Docker Compose runs the API, the Vite dev server, MongoDB 7 and Redis 7.

## Roles and permissions

Every membership carries one of five roles, validated on every membership change and checked when
tasks are created or edited:

| Role | Typical person | Can do |
|---|---|---|
| `admin` | Group creator or coordinator | Everything: manage members, roles, visibility, time zone, delete the group |
| `familyMember` | Relatives | Create and edit tasks, medications and vitals; chat; upload documents |
| `careGiver` | Paid or volunteer caregiver | Complete assigned tasks, record doses and vitals; chat |
| `careRecipient` | The person receiving care | See their own plan, record vitals, chat, trigger the panic alert |
| `readonly` | Observers | View only |

```mermaid
stateDiagram-v2
    [*] --> pending: invited or join request
    pending --> active: accepted
    pending --> removed: rejected
    active --> removed: removed by admin or left group
    removed --> pending: re-invited
```

## Panic alert

One tap on the panic button (`POST /api/family-groups/group/:id/panic`) reaches the whole care team
in three ways at once:

```mermaid
sequenceDiagram
    actor P as Care recipient
    participant W as React app
    participant A as Express API
    participant DB as MongoDB
    participant IO as Socket.IO
    participant M as Email service
    actor F as Family and caregivers

    P->>W: Press panic button
    W->>A: POST /api/family-groups/group/:id/panic
    A->>DB: Save "panic-alert" chat message
    A->>IO: emit to room group:id
    IO-->>F: Live alert in the group chat
    A->>DB: Create "Panic Alert!" notification per member
    A->>IO: emit to each room user:id
    IO-->>F: Notification bell lights up
    A->>M: Send urgent email to every member
    M-->>F: Email alert
    A-->>W: 200 OK
```

## Tasks, reminders and background jobs

```mermaid
stateDiagram-v2
    [*] --> pending: created (optional repeat rule)
    pending --> completed: complete
    completed --> pending: un-complete
    pending --> missed: overdue (cron, every 15 min)
    pending --> pending: reassign
    completed --> [*]
    missed --> [*]
```

| Job | Schedule | What it does |
|---|---|---|
| Recurring tasks | daily, 00:00 | Creates the next occurrence of daily, weekly and monthly tasks |
| Overdue tasks | every 15 min | Marks pending tasks past their due time as `missed` |
| Task reminders | every minute | Notifies assignees 5 minutes before and at the due time |
| Notification cleanup | daily, 00:00 | Deletes expired and marked-for-deletion notifications |

## Data model

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : has
    FAMILY_GROUP ||--o{ MEMBERSHIP : contains
    USER ||--o{ FAMILY_GROUP : creates
    USER ||--o| CAREGIVER : "profile"
    FAMILY_GROUP ||--o{ CARE_RECIPIENT : "cares for"
    FAMILY_GROUP ||--o{ TASK : has
    FAMILY_GROUP ||--o{ MEDICATION : has
    FAMILY_GROUP ||--o{ CHAT_MESSAGE : has
    FAMILY_GROUP ||--o{ DOCUMENT : stores
    USER ||--o{ VITAL : records
    USER ||--o{ NOTIFICATION : receives
    TASK ||--o{ DOCUMENT : attaches

    USER { string email string firstName string lastName string uid bool isVerified }
    FAMILY_GROUP { string groupName string timeZone bool isPublic }
    MEMBERSHIP { string role string status string onboardingStatus }
    CAREGIVER { string[] skills string[] certifications int experienceYears }
    CARE_RECIPIENT { date dob string primaryCondition }
    TASK { string title string type date dueAt string repeatRule string status }
    MEDICATION { string name string dosage string frequency int supplyCount date refillDate }
    VITAL { string type number value string unit date recordedAt }
    CHAT_MESSAGE { string message string status }
    DOCUMENT { string originalName string mimeType string key }
    NOTIFICATION { string type string title bool isRead date expiresAt }
```

## API reference

All routes are prefixed with `/api` and, except sign-up and log-in, expect
`Authorization: Bearer <token>`. The token can be either the app's own JWT access token or a
Firebase ID token.

| Resource | Base path | Highlights |
|---|---|---|
| Users | `/users` | `signUp`, `login`, `google`, `refresh`, `logout`, `me`, `verify-email`, password reset |
| Family groups | `/family-groups` | CRUD, search, public groups, members, visibility, time zone, **panic** |
| Memberships | `/memberships` | invite (single or bulk), role and status changes, leave group |
| Care recipients | `/care-recipients` | CRUD, by group, by condition, search |
| Caregivers | `/caregivers` | CRUD, by skill or certification, search |
| Tasks | `/tasks` | CRUD, by group, search, complete, un-complete, reassign |
| Medications | `/medications` | CRUD, by group, `record-dose` |
| Vitals | `/vitals` | record, history, latest |
| Chats | `/chats` | messages, recent, search, stats, unread count, mark read, edit, delete |
| Documents | `/documents` | upload to S3, list by user, delete |
| Notifications | `/notifications` | list, unread count, join requests (accept or reject), read-all, cleanup |

<details>
<summary>Full route list</summary>

| Method | Path |
|---|---|
| POST | `/users/signUp`, `/users/login`, `/users/google`, `/users/refresh`, `/users/logout`, `/users/verify-email` |
| GET / PATCH | `/users/me`, `/users/me/password` |
| POST / GET | `/family-groups`, `/family-groups/public/all`, `/family-groups/user/:userId`, `/family-groups/search/:searchTerm` |
| GET / PUT / DELETE | `/family-groups/group/:id` |
| POST / GET / DELETE | `/family-groups/group/:id/members[/:memberId]` |
| PATCH | `/family-groups/group/:id/visibility`, `/family-groups/group/:id/timezone` |
| POST | `/family-groups/group/:id/panic` |
| POST | `/memberships`, `/memberships/bulk`, `/memberships/:groupId/leave` |
| PUT | `/memberships/:membershipId/role`, `/memberships/:membershipId/status` |
| GET | `/memberships/group/:groupId`, `/memberships/pending`, `/memberships/active` |
| POST / GET / PUT / DELETE | `/tasks`, `/tasks/:taskId`, `/tasks/group/:groupId`, `/tasks/search` |
| POST | `/tasks/:taskId/complete`, `/tasks/:taskId/uncomplete`, `/tasks/:taskId/reassign` |
| POST / GET / PUT / DELETE | `/medications`, `/medications/:id`, `/medications/group/:groupId` |
| POST | `/medications/:id/record-dose` |
| POST / GET / DELETE | `/vitals`, `/vitals/history`, `/vitals/latest`, `/vitals/:vitalId` |
| POST / GET | `/chats/:groupId/messages`, `/chats/:groupId/messages/recent`, `/chats/:groupId/messages/search` |
| GET | `/chats/:groupId/stats`, `/chats/:groupId/unread-count` |
| PATCH / PUT / DELETE | `/chats/messages/:messageId[/status]`, `/chats/:groupId/mark-all-read` |
| POST / GET / DELETE | `/documents`, `/documents/user/:userId`, `/documents/:documentId` |
| GET / PATCH / DELETE | `/notifications/user/:userId`, `/notifications/:id/accept`, `/notifications/:id/reject`, `/notifications/:id/read` |

</details>

## Real-time events

Clients connect with `userId` and `userName` in the handshake. Each user joins `user:<id>`, and
each group they open joins `group:<id>`, so members only receive updates for groups they belong to.

| Direction | Event | Payload |
|---|---|---|
| client → server | `join-group`, `leave-group` | `groupId` |
| client → server | `typing` | `{ groupId, isTyping }` |
| client → server | `message-read` | `{ groupId, messageId }` |
| server → client | `user-joined`, `user-left` | `{ userId, userName, timestamp }` |
| server → client | `user-typing` | `{ userId, userName, isTyping }` |
| server → client | `message-read-by` | `{ messageId, userId, userName }` |
| server → client | new messages, notifications, panic alerts | emitted by controllers to `group:<id>` or `user:<id>` |

## Getting started

### With Docker

```bash
git clone https://github.com/SurajGangwani0711/CareConnect.git
cd CareConnect
cp backend/.env.example backend/.env       # fill in secrets
cp frontend/.env.example frontend/.env     # Firebase web config
docker compose up --build
```

| Service | URL |
|---|---|
| React app | http://localhost:5173 |
| API | http://localhost:3000/api |
| MongoDB | mongodb://localhost:27017 |
| Redis | redis://localhost:6379 |

### Without Docker

Requires Node.js 20+, MongoDB 7 and Redis 7 running locally.

```bash
cd backend  && npm install && npm start          # API on :3000
cd frontend && npm install && npm run dev        # app on :5173
node backend/seedDummyData.js                    # optional: demo users, groups and tasks
```

## Configuration

**backend/.env** (template: [`backend/.env.example`](backend/.env.example))

| Variable | Purpose |
|---|---|
| `PORT`, `CLIENT_URL`, `FRONTEND_URL` | Server port and allowed front-end origin |
| `MONGODB_URI`, `REDIS_URL` | Database and cache |
| `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET`, `*_EXPIRY` | JWT signing and lifetimes |
| `FIREBASE_SERVICE_ACCOUNT_PATH` or `FIREBASE_SERVICE_ACCOUNT_JSON` | Firebase Admin, used to verify Google sign-in tokens |
| `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_BUCKET_NAME`, `S3_URL_EXPIRATION` | Document storage |
| `CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Cloudinary client (integration in place, not yet used by any route) |
| `EMAIL_FROM`, `RESEND_API_KEY`, `SMTP_*` | Verification, reset, welcome and panic emails |

**frontend/.env** (template: [`frontend/.env.example`](frontend/.env.example))

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | API base URL |
| `VITE_FIREBASE_*` | Firebase web app config for Google sign-in |

Secrets are never committed: `.env` files and `serviceAccountKey.json` are git-ignored.

## Project structure

```
├── backend/
│   ├── app.js                 Express app, Socket.IO server, cron start-up
│   ├── routes/                one router per resource, mounted in routes/index.js
│   ├── data/                  controllers: business logic per resource
│   ├── models/                Mongoose schemas (11 collections)
│   ├── middlewares/auth.js    JWT or Firebase ID-token authentication
│   ├── services/cronService.js  recurring tasks, missed tasks, reminders, cleanup
│   ├── integrations/          S3, Cloudinary, Firebase Admin, email
│   ├── utils/                 validation, task helpers, email sending
│   ├── seedDummyData.js       demo data
│   └── dockerfile
├── frontend/
│   ├── src/pages/             landing, auth, onboarding, home, tasks, documents
│   ├── src/components/        chat, family groups, medications, tasks, vitals, notifications
│   ├── src/context/           auth and theme providers
│   ├── src/api/               Axios client and resource APIs
│   ├── src/routes/            app and private routes
│   ├── src/utils/socket.js    Socket.IO client
│   └── dockerfile
└── docker-compose.yml         api + web + mongo + redis
```

## Tech stack

| Layer | Technologies |
|---|---|
| Front end | React 19, Vite 7, React Router 7, Tailwind CSS 4, Framer Motion, Recharts, react-big-calendar, Axios |
| Back end | Node.js, Express 5, Mongoose 8, Zod, node-cron, Multer |
| Real time | Socket.IO 4 |
| Auth | JWT (access + refresh), bcrypt, Firebase Auth (Google) with Firebase Admin verification |
| Storage | MongoDB 7, AWS S3 (pre-signed URLs), Redis 7 (client wired, not yet used) |
| Email | Resend, Nodemailer (SMTP) |
| DevOps | Docker, Docker Compose |

## Known limitations and roadmap

- **Socket authentication.** The Socket.IO handshake trusts the `userId` it is given. The next step
  is verifying the same JWT or Firebase token as the REST API.
- **Background jobs.** Cron jobs run inside the API process. Running more than one API instance
  would need a job queue or leader election.
- **CORS.** CORS is open to any origin for local-network testing and should be restricted in
  production.
- **Redis and Cloudinary.** Both clients are wired up but not yet used. Redis is intended for
  caching group membership checks and unread counts, and Cloudinary for profile images.
- **Tests.** There is no automated test suite yet. API integration tests with a test database are
  the first addition.

---

Designed and built by **[Suraj Gangwani](https://github.com/SurajGangwani0711)**.
