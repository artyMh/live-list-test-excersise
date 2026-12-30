## Requirements

To build & run this codebase you will need:
- NodeJS v24
- - pnpm v12

## Start

## Docker

### Compose

Go to root directory and run `docker compose up`

### Without compose

Frontend:
```bash
cd apps/frontend
docker build -t frontend -f Dockerfile ../..
```

Backend:
```bash
cd apps/backend
docker build -t backend -f Dockerfile ../..
```

### Start dev locally

- Create `.env` configuration files for `backend` and `frontend` from `.env.example` inside each apps
- Install dependencies `pnpm i`
- Backend
  - build `pnpm run build:backend`
  - run `pnpm run start:backend`
- Frontend
  - build `pnpm run build:frontend`
  - run `pnpm run start:frontend`

Default url for frontend is http://localhost:3000
Default url for backend is http://localhost:4000

<br />

## Stack

### Frontend

- TypeScript + ESLint
- Vite
- React
- React Router
- Zustand
- Socket.IO Client
- Docker

### Backend

- TypeScript + ESLint
- Express
- Socket.IO
- Docker

<br />

## Repository Organisation

This repository is monorepo done with NPM Workspaces

- `apps/backend` - backend part of application, containing business and WebSocket logic
- `apps/frontend` - frontend part of application, works with backend
- `packages/core` - things which are shared between multiple apps (DTOs, etc)


## What could be better

- Create eslint-config
- Create typescript-config
- Add turborepo
- Migrate from Mantine to Shadcn
  - https://github.com/neigebaie/shadcn-ui-tree-view
- Update to React v19
- Add handler for offline
- Add disconnect button
- Add leave page handler to make an websocket event
- Add route layout elements & add handle for 404?
- Add better toast messages with usernames and items
- Add `eslint-plugin-jsx-a11y`
- Use `zod` for object schema validator (and possibly add it to `core`?) ?
  - https://github.com/mantinedev/mantine-form-zod-resolver/issues/2
- Rework project foldering (bring apps, packages/core)
  - Share DTOs between FE/BE better: `core` workspace
  - Add config `typescript` to be shared from root
  - Add config `eslint` to be shared from root
- Nodejs add `helmet`, remove `frameguard` & `x-xss-protection`
- Fix cors between dev & prod run
- Update:
  - Node to v22 and npm 11
  - React v19 + Mantine
  - SocketIO to version 4.8.0+ (https://socket.io/docs/v4/changelog/4.8.0) for transport feature using
- Add husky
- Add home page with login
  - https://socket.io/get-started/private-messaging-part-1/
  - https://blog.logrocket.com/authentication-react-router-v6/
- Animate routing https://medium.com/@antonio.falcescu/animating-react-pages-with-react-router-dom-outlet-and-framer-motion-animatepresence-bd5438b3433b
  - https://github.com/orgs/mantinedev/discussions/1072
- Mby make zustand stores to be created/deleted dynamically
  - https://tkdodo.eu/blog/zustand-and-react-context
- Add unit tests
- Add e2e tests
- Add .editor config
- Add translate?

<br />

## How to's

### Backend docker build

Build & run `apps/backend` image:

1. Go to root directory and run docker image build:
    - `docker build -t live-list-backend . -f Dockerfile.backend`

2. Then run created image
    - `docker run -dp 4000:4000 live-list-backend`
  
### Frontend docker build

Build & run `apps/frontend` image:

1. Go to root directory and run docker image build:
    - `docker build -t live-list-frontend . -f Dockerfile.frontend`
2. Then run created image
    - `docker run -dp 80:3000 live-list-frontend`

<br/>


DBs info:
https://www.suprsend.com/post/how-to-build-a-real-time-chat-app-with-mern-stack-and-suprsend-javascript-sdk
https://github.com/nik-l9/Chatting-App/tree/main
https://www.mongodb.com/community/forums/t/advice-for-chat-schema-design/114166/8
https://www.reddit.com/r/mongodb/comments/1g3jxak/advice_needed_for_chat_application_schema_design/
https://insideofcode.com/which-is-better-for-your-chat-app-mongodb-or-postgresql/
https://www.reddit.com/r/Database/comments/1fw866e/would_mongodb_be_scalable_choice_for_a_chat_app/