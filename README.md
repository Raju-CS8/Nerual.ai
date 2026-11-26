<a id="top"></a>

<div align="center">

# NEURALIQ

NEURALIQ is a web application for AI chat, document Q&A, and shared team workspaces.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Yjs](https://img.shields.io/badge/Yjs-6C47FF?style=for-the-badge)
![TipTap](https://img.shields.io/badge/TipTap-0D0D0D?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=for-the-badge&logo=razorpay&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

![Vercel](https://img.shields.io/badge/Vercel_config-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render_config-46E3B7?style=for-the-badge&logo=render&logoColor=black)

</div>

---

## 📑 Contents

- [🌐 Overview](#overview)
- [🎯 Project objectives](#project-objectives)
- [✨ Implemented features](#implemented-features)
- [🧰 Technology stack](#technology-stack)
- [🏗️ System architecture](#system-architecture)
- [🗄️ Data model](#data-model)
- [📡 API reference](#api-reference)
- [⚙️ Core technical details](#core-technical-details)
- [📁 Repository structure](#repository-structure)
- [🖼️ Outputs and demo assets](#outputs-and-demo-assets)
- [🛠️ Setup](#setup)
- [🚀 Usage](#usage)
- [🧪 Testing](#testing)
- [☁️ Deployment configuration](#deployment-configuration)
- [📝 Implementation notes](#implementation-notes)
- [👤 Author](#author)

---

<a id="overview"></a>

## 🌐 Overview

NEURALIQ combines a React single-page interface with an Express API and MongoDB
storage. Users can hold standalone AI conversations, upload documents for
summaries and questions, and create shared workspaces with member management,
workspace chat, and collaborative notes.

The codebase includes a browser client, backend routes and services, Mongoose
models, and backend tests. Live-service availability and hosted performance are
not established by the repository.

---

<a id="project-objectives"></a>

## 🎯 Project objectives

The project blueprint describes these objectives, which are represented in the
current application:

- 👥 Provide shared workspaces for team chat and document collaboration.
- 📄 Let users ask an AI assistant about uploaded documents.
- 🛡️ Support workspace membership, presence, and role-based operations.
- 📊 Track AI token usage and enforce plan limits.
- 🔑 Offer email/password authentication and Google OAuth.

---

<a id="implemented-features"></a>

## ✨ Implemented features

- 🔐 **Authentication and profile:** email/password signup and login, JWT-protected
  API requests, Google OAuth, profile-name updates, and avatar uploads.
- 💬 **Standalone AI chat:** persistent chat history, rename/delete, Markdown
  rendering, and client-side PDF or DOCX export.
- 📄 **Document summaries and Q&A:** PDF, DOCX, and TXT extraction with an AI
  summary; follow-up questions use supplied document text.
- 👥 **Shared workspaces:** create or join with a share code, workspace chat,
  document upload, notes, collaborator management, and chat-history clearing.
- 🔎 **Workspace document retrieval:** extracted text is split into overlapping
  chunks and selected using keyword frequency before being sent as context to
  the model.
- ⚡ **Realtime UI updates:** Socket.IO events cover workspace presence, messages,
  typing indicators, and document-added notifications.
- ✍️ **Collaborative editor:** TipTap and Yjs provide a shared editor with presence
  cursors. Notes are also sent to the API as HTML for storage.
- 💳 **Plans and payments:** plan data is loaded from MongoDB; Razorpay order
  creation, payment verification, webhook processing, transaction history, and
  PDF receipts are implemented.
- 📈 **Usage and admin views:** daily usage summaries and a monthly plan cap are
  exposed by the API. Admin-only endpoints provide billing analytics,
  transactions, and audit-log data.
- 🎨 **Theme and layout:** the client has a light/dark theme switch and
  responsive navigation.

---

<a id="technology-stack"></a>

## 🧰 Technology stack

| Layer | Technologies | Verified use |
|---|---|---|
| Frontend | React, Vite, JavaScript/JSX | Client app and development/build scripts |
| Styling | Tailwind CSS, PostCSS | Utility styles, theme tokens, and CSS processing |
| Rich text / collaboration | TipTap, Yjs, `y-websocket` | Workspace editor and collaborative cursors |
| Realtime | Socket.IO client and server; `ws` | Workspace events and a WebSocket relay |
| Backend | Node.js, Express | HTTP API and server process |
| Database | MongoDB, Mongoose | Persisted user, workspace, chat, plan, payment, usage, and audit data |
| AI | Groq SDK | Chat, document summaries, and workspace answers use `openai/gpt-oss-120b` |
| Authentication | `jsonwebtoken`, `bcryptjs`, Passport, Google OAuth | Bearer JWTs, password hashing, and Google sign-in |
| Documents and receipts | `pdf-parse`, `mammoth`, `multer`, PDFKit | Text extraction, in-memory uploads, and PDF payment receipts |
| Payments and email | Razorpay, Nodemailer | Order/payment flows and optional SMTP notifications |
| Security / validation | Helmet, CORS, `express-rate-limit`, `express-validator` | HTTP headers, origin policy, request throttles, and payment request validation |
| Testing / tooling | Jest, Supertest, Nodemon, ESLint | Backend tests, dev restart, and frontend linting |
| Frontend utilities | `react-markdown`, `remark-gfm`, Recharts, jsPDF, `docx`, `file-saver`, Vercel Analytics | Markdown display, admin chart, chat exports, and analytics component |

Dependency names are taken from the frontend/backend manifests and lockfiles;
the table lists packages with corresponding code references.

---

<a id="system-architecture"></a>

## 🏗️ System architecture

The browser uses JSON/multipart HTTP requests for application operations.
Socket.IO carries workspace events separately from the REST API. The Yjs editor
uses a WebSocket path handled by a custom `ws` relay. MongoDB stores application
records; backend controllers call Groq for AI responses and summaries.

```mermaid
flowchart LR
    Browser["React client<br/>Vite"]
    API["Express API<br/>routes + middleware + controllers"]
    SIO["Socket.IO<br/>workspace events"]
    YWS["WebSocket relay<br/>/yjs"]
    DB[("MongoDB<br/>Mongoose models")]
    Groq["Groq API<br/>openai/gpt-oss-120b"]
    RZ["Razorpay"]
    SMTP["SMTP server"]

    Browser -->|"HTTP / JSON / multipart"| API
    Browser <-->|"Socket.IO events"| SIO
    Browser <-->|"Yjs WebSocket messages"| YWS
    API <--> DB
    API -->|"chat, document summary / Q&A"| Groq
    API <-->|"orders, payment verification / webhook"| RZ
    API -.->|"payment notifications when configured"| SMTP

    classDef client fill:#61DAFB,stroke:#20232A,color:#20232A,stroke-width:2px
    classDef server fill:#68A063,stroke:#2F4F2C,color:#FFFFFF,stroke-width:2px
    classDef realtime fill:#8B5CF6,stroke:#4C1D95,color:#FFFFFF,stroke-width:2px
    classDef database fill:#47A248,stroke:#1B5E20,color:#FFFFFF,stroke-width:2px
    classDef external fill:#F59E0B,stroke:#92400E,color:#1F2937,stroke-width:2px
    class Browser client
    class API server
    class SIO,YWS realtime
    class DB database
    class Groq,RZ,SMTP external
```

Express, Socket.IO, and the Yjs WebSocket upgrade handler are initialized by
the same Node.js server process.

### 🔄 Request and data flow

1. The client stores its JWT in browser local storage and sends it as a Bearer
   token to protected REST endpoints.
2. Express route middleware authenticates requests and, where configured,
   applies usage limits or workspace/admin role checks.
3. Controllers read/write Mongoose models. AI-facing controllers build prompts
   and call the Groq SDK.
4. Workspace events are emitted to Socket.IO rooms. The collaborative editor
   exchanges Yjs updates over `/yjs`; notes HTML is separately saved through
   workspace REST endpoints.
5. Payment routes create local `Payment` records and use Razorpay signatures
   for checkout verification and webhooks.

---

<a id="data-model"></a>

## 🗄️ Data model

The application uses seven Mongoose models. These are MongoDB collections;
workspace collaborators, documents, and messages, and chat messages, are
embedded subdocuments.

| Model | Fields and structure | Indexes / references |
|---|---|---|
| `User` | `name`, `email`, `password`, `googleId`, `avatar`, `plan`, `isAdmin`, `tokensUsed`, `monthlyTokensUsed`, `usageResetAt`, `documentsProcessed`, timestamps | `email` unique; `googleId` unique and sparse |
| `Workspace` | `userId`, `name`, `shareCode`, `collaborators[]` (`userId`, `name`, `email`, `role`, `status`, `joinedAt`), `documents[]` (`fileName`, `extractedText`, `chunks[]`, uploader fields and time), `messages[]` (`role`, `content`, `userName`, `createdAt`), `notes`, timestamps | `userId` and collaborator/document uploader IDs reference `User`; `shareCode` unique |
| `Chat` | `userId`, `title`, `messages[]` (`role`, `content`, `createdAt`), timestamps | `userId` references `User` |
| `Usage` | `userId`, `date`, `tokensUsed`, `messagesCount`, `documentsCount`, timestamps | `userId` references `User`; unique compound `{ userId, date }` |
| `Plan` | `planId`, `name`, `description`, `priceInPaise`, `currency`, `billingCycle`, `features[]`, `tokenLimit`, `isActive`, `sortOrder`, timestamps | `planId` unique/indexed; `isActive` indexed |
| `Payment` | `userId`, `plan`, `orderId`, `paymentId`, `signature`, `amount`, `currency`, `status`, `receiptNumber`, `failureReason`, timestamps | `userId` references `User`; `orderId` unique; `paymentId` and `receiptNumber` unique+sparse; compound `{ userId, status, createdAt }` |
| `AuditLog` | `eventType`, `userId`, `paymentId`, `ipAddress`, `userAgent`, `metadata`, timestamps | Optional references to `User` and `Payment`; indexes on `{ userId, createdAt }` and `{ eventType, createdAt }` |

Workspace collaborator roles are `Admin`, `Developer`, `Designer`, `Analyst`,
`Manager`, and `Viewer`; statuses are `Online`, `Offline`, and `Busy`. Message
roles in `Chat` and `Workspace` are `user` and `assistant`.

```mermaid
erDiagram
    USER ||--o{ CHAT : owns
    USER ||--o{ USAGE : has
    USER ||--o{ PAYMENT : makes
    USER ||--o{ WORKSPACE : owns
    USER o|--o{ AUDIT_LOG : associated_with
    PAYMENT o|--o{ AUDIT_LOG : referenced_by
    PLAN ||--o{ PAYMENT : plan_slug
    WORKSPACE {
        ObjectId userId
        String name
        String shareCode
        Array collaborators
        Array documents
        Array messages
        String notes
    }
    USER {
        String name
        String email
        String password
        String googleId
        String plan
        Boolean isAdmin
        Number monthlyTokensUsed
    }
    CHAT {
        ObjectId userId
        String title
        Array messages
    }
    USAGE {
        ObjectId userId
        String date
        Number tokensUsed
        Number messagesCount
        Number documentsCount
    }
    PLAN {
        String planId
        Number priceInPaise
        String billingCycle
        Number tokenLimit
        Boolean isActive
    }
    PAYMENT {
        ObjectId userId
        String plan
        String orderId
        String paymentId
        Number amount
        String status
    }
    AUDIT_LOG {
        String eventType
        ObjectId userId
        ObjectId paymentId
        Object metadata
    }
```

`Payment.plan` stores the stable `Plan.planId` slug; it is not a MongoDB
document reference. Plan values above are schema fields, not a claim about the
current production database.

---

<a id="api-reference"></a>

## 📡 API reference

Protected endpoints require `Authorization: Bearer <JWT>`, except where noted.
JSON response fields below are the successful response shape returned by the
controller; error responses are generally `{ "error": "..." }`.

### 🔐 Health and authentication

| Method | Path | Auth | Request | Successful response |
|---|---|---|---|---|
| GET | `/` | None | — | `{ status: "ok", message: ... }` |
| POST | `/api/auth/signup` | None | JSON: `name`, `email`, `password` | `201 { success, token, user }` |
| POST | `/api/auth/login` | None | JSON: `email`, `password` | `{ success, token, user }` |
| GET | `/api/auth/me` | JWT | — | `{ success, user }` |
| POST | `/api/auth/avatar` | JWT | Multipart field `avatar` (image, max 5 MB) | `{ success, user }` |
| PATCH | `/api/auth/name` | JWT | JSON: `name` | `{ success, user }` |
| GET | `/auth/google` | Passport OAuth | Starts Google OAuth flow | Redirect to Google |
| GET | `/auth/google/callback` | Passport OAuth | Google callback | Redirect with JWT query parameter on success |

### 💬 Standalone chat and files

| Method | Path | Auth | Request | Successful response |
|---|---|---|---|---|
| POST | `/api/chat` | JWT + usage limit | JSON: `message`; optional `chatId`, `history[]` | `{ success, reply, tokensUsed, chatId }` |
| GET | `/api/chat/history` | JWT | — | `{ success, chats }` |
| GET | `/api/chat/stats` | JWT | — | `{ success, stats[] }` (daily usage records) |
| GET | `/api/chat/usage-summary` | JWT | — | `{ success, plan, monthlyTokensUsed, tokenLimit, remaining, percentUsed, resetsOn }` |
| GET | `/api/chat/:id` | JWT | Chat ID path parameter | `{ success, chat }` |
| PATCH | `/api/chat/:id/rename` | JWT | JSON: `title` | `{ success, chat }` |
| DELETE | `/api/chat/:id` | JWT | Chat ID path parameter | `{ success: true }` |
| POST | `/api/files/upload` | JWT + usage limit | Multipart field `file` (PDF/TXT/DOCX, max 50 MB) | `{ success, fileName, summary, extractedText, tokensUsed }` |
| POST | `/api/files/chat` | JWT + usage limit | JSON: `question`, `pdfText` | `{ success, reply, tokensUsed }` |

### 👥 Workspaces

All paths below are under `/api/workspace`.

| Method | Path | Auth / role | Request | Successful response |
|---|---|---|---|---|
| GET | `/` | JWT | — | `{ success, workspaces }` |
| POST | `/` | JWT | JSON: optional `name` | `{ success, workspace }` |
| POST | `/join` | JWT | JSON: `shareCode` | `{ success, workspace }` |
| POST | `/:workspaceId/chat` | JWT + workspace member | JSON: `message`; optional `history[]` | `{ success, reply }` |
| POST | `/:workspaceId/documents` | JWT + workspace member | Multipart field `file` (PDF/TXT/DOCX, max 50 MB) | `{ success, workspace, message }` |
| DELETE | `/:workspaceId/messages` | JWT + workspace member | — | `{ success: true }` |
| DELETE | `/:workspaceId/leave` | JWT | Workspace ID path parameter | `{ success: true }` |
| DELETE | `/:workspaceId/documents/:docIndex` | JWT + admin or owner | Document index path parameter | `{ success, workspace }` |
| DELETE | `/:workspaceId/collaborator/:collabIndex` | JWT + admin or owner | Collaborator index path parameter | `{ success: true }` |
| PATCH | `/:workspaceId/collaborator/:collabId/role` | JWT + admin or owner | JSON: optional `role`, `status` | `{ success, collaborator }` |
| PATCH | `/:workspaceId/rename` | JWT + owner | JSON: `name` | `{ success, workspace }` |
| DELETE | `/:workspaceId` | JWT + owner | Workspace ID path parameter | `{ success: true }` |
| GET | `/:workspaceId/notes` | JWT + workspace member | — | `{ success, notes }` |
| PATCH | `/:workspaceId/notes` | JWT + workspace member | JSON: `notes` | `{ success: true }` |

### 💳 Plans, payments, and billing

All paths below are under `/api/subscription`.

| Method | Path | Auth | Request | Successful response |
|---|---|---|---|---|
| GET | `/plans` | None | — | `{ success, plans }` |
| POST | `/create-order` | JWT | JSON: optional `planId` (defaults to `pro`) | `{ success, orderId, amount, currency, keyId, user }`; may return an already-purchased response |
| POST | `/verify-payment` | JWT | JSON: `razorpay_order_id`, `razorpay_payment_id`, `razorpay_signature` | `{ success, alreadyProcessed, message, user, transactionId, receiptNumber }` |
| POST | `/downgrade` | JWT | — | `{ success, user }` |
| GET | `/transactions` | JWT | — | `{ success, transactions }` |
| GET | `/receipt/:transactionId` | JWT | MongoDB transaction ID path parameter | PDF response stream |
| POST | `/webhook` | Razorpay signature, not JWT | Raw JSON body and `X-Razorpay-Signature` header | `{ received: true, outcome }` |

### 🛡️ Admin billing

All paths below are under `/api/admin` and require both a JWT and
`isAdmin === true`.

| Method | Path | Query parameters | Successful response |
|---|---|---|---|
| GET | `/overview` | — | `{ success, overview }` |
| GET | `/revenue-chart` | `months` (default 6; clamped 1–24) | `{ success, chart }` |
| GET | `/daily-revenue-chart` | `days` (default 30; clamped 1–90) | `{ success, chart }` |
| GET | `/transactions` | `status` (`paid`, `failed`, `all`), `page`, `limit` | `{ success, transactions, total, page, totalPages }` |
| GET | `/audit-logs` | `eventType`, `page`, `limit` | `{ success, logs, total, page, totalPages }` |

---

<a id="core-technical-details"></a>

## ⚙️ Core technical details

### 🤖 AI and document retrieval

The standalone chat, standalone file, and workspace controllers call the Groq
SDK with the model identifier `openai/gpt-oss-120b`. Workspace document text is
split into 1,500-character chunks with a 200-character overlap. The retrieval
helper counts occurrences of query words longer than three characters, selects
top-scoring chunks, and restores document order before constructing the prompt.
This is keyword scoring, not embedding/vector search.

Standalone uploads use PDF parsing, DOCX text extraction, or UTF-8 text
decoding. The summary prompt receives up to 4,000 characters from an 8,000
character extracted-text preview. Workspace uploads store the first 8,000
characters as a preview and store chunk arrays separately.

### 🔒 Authentication, authorization, and validation

- Passwords are hashed with `bcryptjs` using 12 salt rounds.
- REST authentication reads a Bearer JWT, verifies it, loads the user, and
  removes the password field before attaching it to the request.
- Workspace route middleware checks owner, admin, or member membership depending
  on the endpoint. Admin billing uses the separate `User.isAdmin` flag.
- Payment input is checked with `express-validator`. Checkout and webhook HMAC
  signatures are compared with `crypto.timingSafeEqual`; webhook verification
  uses the captured raw request body.
- Avatar uploads are limited to 5 MB and image extensions; document routes
  accept PDF, TXT, and DOCX in memory, up to 50 MB.
- Helmet, a configured CORS origin list, and route-specific rate limiters are
  configured in `backend/server.js`.
- The server configures a general limit of 100 requests per 15 minutes,
  authentication routes at 10 per 15 minutes, chat at 30 per minute, file
  routes at 20 per hour, and payment order/verification at 15 per 15 minutes.

### 🔔 Usage, payments, and notifications

Monthly token usage resets lazily when the user next reaches the usage-limit
middleware in a new calendar month. The token cap is read from the active
`Plan` record. The plan seeder's defaults are a Free plan with a 100,000-token
monthly limit and a Pro plan priced at 9,900 paise with lifetime billing and no
token cap; existing database plan records are not overwritten by the seeder.

Payment processing stores local order/payment records, verifies signatures,
handles duplicate webhook deliveries, and updates the user's plan after
verification. SMTP payment emails are attempted only when the required email
settings are present; email failures are logged and do not fail payment
processing.

### ⚡ Realtime and error handling

Socket.IO emits workspace presence, chat, typing, and document-added events.
The Yjs WebSocket relay and Socket.IO server use separate transports. HTTP
handlers return JSON errors for many failures; database connection failure
causes the backend process to exit. There is no queue or separate worker
process in the repository.

---

<a id="repository-structure"></a>

## 📁 Repository structure

```text
.
├── backend/
│   ├── __tests__/       # Jest/Supertest tests
│   ├── config/          # MongoDB, Passport, and Razorpay setup
│   ├── controllers/     # HTTP handlers and business-flow orchestration
│   ├── middleware/      # JWT, usage, payment validation, and role guards
│   ├── models/          # Seven Mongoose schemas
│   ├── routes/          # API and OAuth route definitions
│   ├── scripts/         # Plan seeder and admin CLI
│   ├── services/        # Payments, plans, receipts, email, audit, analytics
│   ├── uploads/         # Two checked-in PDF files
│   ├── utils/           # Receipt number and structured logger
│   ├── package.json     # Backend scripts and dependencies
│   ├── render.yaml      # Render backend service settings
│   └── server.js        # Express, Socket.IO, Yjs relay, and startup
└── frontend/
    ├── public/          # Favicon, icon symbols, and logo image assets
    ├── src/
    │   ├── assets/      # Hero art and Vite/React template assets
    │   ├── components/  # Sidebar and collaborative editor
    │   ├── hooks/       # Socket.IO hook
    │   ├── pages/       # Dashboard, chat, files, workspace, team, admin, pricing, settings, login
    │   ├── api.js       # HTTP client helpers
    │   ├── App.jsx      # Session state and page selection
    │   └── main.jsx     # React entry point
    ├── index.html       # Vite HTML entry
    ├── eslint.config.js # Frontend lint rules
    ├── postcss.config.js # Tailwind CSS processing
    ├── tailwind.config.js # Styling configuration
    ├── package.json     # Frontend scripts and dependencies
    ├── vercel.json      # SPA rewrite
    └── vite.config.js   # Vite React plugin
```

---

<a id="outputs-and-demo-assets"></a>

## 🖼️ Outputs and demo assets

The application returns JSON for chat and workspace operations, AI-generated
chat replies and document summaries, and a streamed PDF receipt for a verified
payment. The repository contains branding/template images and two PDF files in
`backend/uploads/`; it does not contain application screenshots or a GIF demo.
No live benchmark or AI-accuracy result is recorded in the source.

---

<a id="setup"></a>

## 🛠️ Setup

### 📋 Prerequisites

> [!NOTE]
> Install Node.js and npm. The repository does not declare supported Node.js/npm
> versions.

<!-- TODO: add supported Node.js and npm versions; not found in repository -->

### 📥 Clone and install

```bash
git clone https://github.com/Raju-CS8/Nerual.ai.git
cd Nerual.ai

cd backend
npm install
```

Create `backend/.env` with the variable names needed by the integrations you
intend to run. The checked-in `backend/.env.example` and
`backend/.env.email.example` are empty.

```dotenv
PORT=5000
MONGO_URI=<MongoDB connection URI>
JWT_SECRET=<secret used to sign JWTs>
JWT_EXPIRES_IN=<JWT expiry value>
GROQ_API_KEY=<Groq API key>
FRONTEND_URL=<allowed frontend origin>

# Google OAuth
GOOGLE_CLIENT_ID=<Google OAuth client ID>
GOOGLE_CLIENT_SECRET=<Google OAuth client secret>
GOOGLE_CALLBACK_URL=<OAuth callback URL>

# Razorpay payments
RAZORPAY_KEY_ID=<Razorpay key ID>
RAZORPAY_KEY_SECRET=<Razorpay key secret>
RAZORPAY_WEBHOOK_SECRET=<Razorpay webhook secret>

# Optional SMTP payment email
EMAIL_HOST=<SMTP host>
EMAIL_PORT=<SMTP port>
EMAIL_USER=<SMTP username>
EMAIL_PASS=<SMTP password>
EMAIL_SECURE=<true or false>
EMAIL_FROM=<sender address>
```

Start the backend from `backend/`:

```bash
npm run dev
```

From the repository root, in a second terminal, install and start the frontend:

```bash
cd frontend
npm install
```

Set `VITE_API_URL` and `VITE_SOCKET_URL` in the frontend environment if the
backend is not at the client's local defaults (`http://localhost:5000/api`
and `http://localhost:5000` respectively). Then run:

```bash
npm run dev
```

> [!IMPORTANT]
> `MONGO_URI` must point to a database the backend can connect to. Configure
> Google OAuth and Razorpay settings when using those flows. Keep all credentials
> outside source control.

---

<a id="usage"></a>

## 🚀 Usage

### 🔑 Sign in and request an AI response

After signing up or logging in through the client, the API returns a JWT. A
standalone chat request uses that token:

```bash
curl -X POST http://localhost:5000/api/chat ^
  -H "Authorization: Bearer <JWT>" ^
  -H "Content-Type: application/json" ^
  -d "{\"message\":\"Summarize the key idea\"}"
```

The response contains `success`, `reply`, `tokensUsed`, and `chatId`.

### 🏢 Create a workspace

```bash
curl -X POST http://localhost:5000/api/workspace ^
  -H "Authorization: Bearer <JWT>" ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"Project workspace\"}"
```

The response includes the created workspace and its generated share code. A
collaborator can submit that code to `POST /api/workspace/join`. Workspace
members can upload documents and ask workspace chat questions through the
routes listed in the [API reference](#api-reference).

---

<a id="testing"></a>

## 🧪 Testing

Backend tests use Jest and Supertest. From `backend/`:

```bash
npm test
```

> [!CAUTION]
> Some tests connect to MongoDB through `MONGO_URI`, create test records, and
> delete those records during cleanup. Use a dedicated test database, not a
> production database. Tests cover authentication, chunking/retrieval, payment
> signature checks, plan lookup, admin and workspace role middleware, usage-reset
> date logic, and workspace routes. The repository does not document a frontend
> test command or test suite.

---

<a id="deployment-configuration"></a>

## ☁️ Deployment configuration

- `backend/render.yaml` declares a Node web service named `neuraliq-backend`,
  with `npm install` as its build command and `node server.js` as its start
  command.
- `frontend/vercel.json` rewrites requests to `/`, supporting the frontend
  single-page application.
- The frontend provides `build` and `preview` npm scripts; the backend provides
  `start`. No Docker configuration or CI workflow is present.
- Runtime environment values must be configured by the deployment environment;
  the Render YAML only sets `PORT`.

---

<a id="implementation-notes"></a>

## 📝 Implementation notes

> [!WARNING]
> These are observable caveats in the current repository, not claims about
> runtime incidents:

- The custom Yjs relay broadcasts each incoming frame to all connected Yjs
  clients; it does not scope broadcasts by the workspace name in the URL.
  Workspace-level isolation should not be inferred from the relay.
- `CollaborativeEditor.jsx` fetches saved notes into local storage, but the
  fetched value is not loaded into the newly created Yjs document/editor in the
  current component.
- Workspace note API endpoints permit any workspace member, while the editor
  UI disables editing for a `Viewer`; route-level authorization and client-side
  editor affordances are not identical.
- The seeded Pro plan is a one-time 9,900-paise purchase, but Dashboard and
  Settings contain display text saying ₹499/month. The pricing page reads plan
  data from the database.
- Dashboard insight/topic copy and some chart visuals are static UI content.
  The Team activity list is built from stored document records, although the
  view labels it “Live”; its “Active Now” figure is derived from teammate count.
- The login screen displays a “Forgot password?” label, but no password reset
  route or action is implemented.
- The realtime Socket.IO/Yjs paths do not use the REST JWT middleware. Review
  realtime authentication and workspace authorization separately before
  relying on REST permissions to protect those channels.

---

<a id="author"></a>

## 👤 Author

**Raju P** · [GitHub](https://github.com/Raju-CS8)

[![GitHub](https://img.shields.io/badge/GitHub-Raju--CS8-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Raju-CS8)

<p align="right"><a href="#top">⬆ Back to top</a></p>
