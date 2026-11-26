# Full-Stack Learning Plan: Backend First

## What to start with

Learn the backend first, but do not start with "APIs" directly. An API is what you _build_ in Stage 2, and it only makes sense once you understand HTTP and async JavaScript. The order is:

**How the web works → JavaScript for backend → Node + TypeScript → APIs with Express → Database → Auth → API polish → Deploy → Frontend on top → Production skills**

Most of the backend material already exists in this repo. The [Backend Roadmap](2%20Backend/Roadmap%20&%20Tech%20Stack.md) and the notes for each phase follow this exact order, built around one project: AlgoRift (problems, submissions and a leaderboard). This plan adds three things around that roadmap:

- the foundations to do before it
- the frontend to build after it
- sources for each step

Use the notes as the main textbook and the sources below when a note does not click.

## How to use this plan

- **Pace:** about 10-12 hours a week (around 1 hour each weekday and 3-4 hours on each weekend day). Studying full-time, halve the weeks.
- **Rhythm:** read or watch on weekdays, build on weekends.
- **One project throughout:** keep growing AlgoRift rather than starting new tutorial apps.
- **AI rule:** type the code yourself. Use AI to explain an error or a concept, not to write the feature. If you cannot rebuild something without AI, it is not learned yet.
- **Gate:** only move on when that stage's "Done when" is true.

## Timeline at a glance

| Stage | Focus                             | Weeks      | You will have                                   |
| ----- | --------------------------------- | ---------- | ----------------------------------------------- |
| 0     | Foundations: web, JavaScript, Git | 1-2        | A Node script that fetches JSON; code on GitHub |
| 1     | Node.js and TypeScript            | 3-4        | A `/health` endpoint on raw Node                |
| 2     | REST APIs with Express            | 5-6        | A CRUD API, with data in memory                 |
| 3     | Databases: SQL, Postgres, Prisma  | 7-9        | The API saving data to Postgres                 |
| 4     | Auth, validation and security     | 10-11      | Register, login and protected routes            |
| 5     | API polish                        | 12         | Pagination, filters and a leaderboard           |
| 6     | Deploy                            | 13         | A live API on a public URL                      |
| 7     | Frontend on top of the API        | 14-18      | A live full-stack app                           |
| 8     | Production skills                 | 19-23      | Tests, Docker, CI/CD and caching                |
| 9     | Keep going                        | after that | System design, an AI feature and TPM practice   |

**Total: about 5 to 6 months part-time.**

## Progress tracker

- [ ] Stage 0: Foundations
- [ ] Stage 1: Node.js and TypeScript
- [ ] Stage 2: REST APIs with Express
- [ ] Stage 3: Databases
- [ ] Stage 4: Auth, validation and security
- [ ] Stage 5: API polish
- [ ] Stage 6: Deploy
- [ ] Stage 7: Frontend on top of the API
- [ ] Stage 8: Production skills
- [ ] Stage 9: Keep going

---

## Stage 0: Foundations (Weeks 1-2)

**Goal:** understand what happens between the browser and the server and get fluent in the async JavaScript every backend uses.

### 0.1 How the web works

- [ ] Client and server: request and response
- [ ] URL anatomy: protocol, domain, port, path, query string
- [ ] DNS: how a domain name turns into an IP address
- [ ] HTTP methods: GET, POST, PUT, PATCH, DELETE
- [ ] Status code families: 2xx success, 3xx redirect, 4xx client error, 5xx server error
- [ ] Headers: `Content-Type`, `Authorization`, `Cookie`
- [ ] Body, usually JSON
- [ ] HTTP is stateless, so cookies and tokens are how a server "remembers" you
- [ ] HTTPS and TLS, at a high level

**Notes:** [0 General](0%20General/) (especially DNS), [HTTP Anatomy](2%20Backend/4%20Express%20Fundamentals/0%20HTTP%20Anatomy.md), [HTTP vs HTTPS](2%20Backend/4%20Express%20Fundamentals/9%20HTTP%20vs%20HTTPS.md)

**Sources:**

- Read: MDN (developer.mozilla.org), "How the web works" and "An overview of HTTP"
- Watch: Traversy Media, "HTTP Crash Course" (YouTube)
- Do: open DevTools → Network on any website and work out what 5 of its requests are doing ([Network Tab Debugging](1%20Frontend/7%20Debugging/5%20Network%20Tab%20Debugging.md) helps)

### 0.2 JavaScript for the backend

- [ ] Modern syntax: `const`/`let`, arrow functions, template literals, destructuring, spread/rest, optional chaining
- [ ] Arrays and objects: `map`, `filter`, `reduce`, `find`, `Object.entries`, `JSON.parse`/`JSON.stringify`
- [ ] Modules: `import`/`export` (ES modules) vs `require` (CommonJS)
- [ ] Async: callbacks → promises → `async`/`await`
- [ ] `Promise.all`
- [ ] `try`/`catch` with async code
- [ ] Event loop: call stack, task queue and microtasks (why Node does not freeze while it waits)
- [ ] Closures, scope and class basics

**Notes:** [JS Theory](1%20Frontend/4%20JavaScript/2%20Theory.md), [JS Theory Part-2](1%20Frontend/4%20JavaScript/3%20Theory%20Part-2.md)

**Sources:**

- Read: javascript.info, the "Promises, async/await" and "Modules" chapters
- Watch: Akshay Saini, "Namaste JavaScript" (YouTube), for the event loop, closures and promises
- Do: write a Node script that fetches data from a free API such as `jsonplaceholder.typicode.com`, filters the result and handles errors

### 0.3 Terminal, Git and npm

- [ ] Terminal: `cd`, `ls`, `mkdir`, `rm`, environment variables
- [ ] Git: `init`, `add`, `commit`, `branch`, `merge`, `push`, `pull`, `.gitignore`
- [ ] npm: `npm init`, `install` vs `install -D`
- [ ] `package.json` scripts
- [ ] `node_modules`, `package-lock.json` and `npx`

**Notes:** [GIT_Workflow](../GIT_Workflow.md)

**Sources:**

- Do: Learn Git Branching (learngitbranching.js.org), interactive and easy
- Read: MIT "The Missing Semester" (missing.csail.mit.edu), Lecture 1: The Shell
- Read: npm docs (docs.npmjs.com), the pages on `package.json` and scripts

### Done when

- [ ] You can explain, step by step, what happens when you type a URL and press Enter
- [ ] You can write an async function that calls an API, with error handling, without looking anything up
- [ ] Your practice code is on GitHub

---

## Stage 1: Node.js and TypeScript (Weeks 3-4)

Backend roadmap **Phase 0**.

**Goal:** run JavaScript and TypeScript on the server, and see a raw HTTP server work before any framework hides it.

### 1.1 The Node.js runtime

- [ ] What Node is: the V8 engine plus libuv, running JavaScript outside the browser
- [ ] Non-blocking I/O and why one thread can serve many requests
- [ ] Built-in modules: `fs`, `path`, `http`, `process` (`process.env`, `process.argv`)
- [ ] Running scripts and `node --watch`

### 1.2 TypeScript essentials

- [ ] Why TypeScript exists and its compile step
- [ ] `tsconfig.json` with `strict: true`
- [ ] Basic types, arrays, objects, `any` vs `unknown`
- [ ] `type` vs `interface`, union types and narrowing
- [ ] Typing functions, optional parameters and return types
- [ ] Generics basics; utility types (`Partial`, `Pick`, `Omit`)
- [ ] Typing async code: `Promise<T>`
- [ ] Running TypeScript: `tsx` in development, `tsc` for the production build

### 1.3 First server

- [ ] `http.createServer`
- [ ] Routing by URL and method yourself, with no framework
- [ ] Returning JSON with the right headers

**Notes:** [3 TypeScript](2%20Backend/3%20TypeScript/0%20Intro.md) (notes 0-9 plus Practice), [Node.js Runtime and the Event Loop](2%20Backend/4%20Express%20Fundamentals/8%20Node.js%20Runtime%20and%20the%20Event%20Loop.md)

**Sources:**

- Read: Node.js "Learn" section (nodejs.org/en/learn), the getting-started pages and the event loop page
- Watch (Hindi, easy): Piyush Garg's Node.js playlist (in [0 Resources](0%20Resources.md)) or Chai aur Code's backend series by Hitesh Choudhary
- Read: TypeScript Handbook, "TypeScript for JavaScript Programmers" (typescriptlang.org/docs)
- Do: Total TypeScript's free "Beginner's TypeScript" tutorial (totaltypescript.com), interactive exercises

**Build:** the Phase 0 checklist: `GET /health` on raw Node with TypeScript.

### Done when

- [ ] `/health` returns JSON
- [ ] You can explain why Node does not block while it waits for a database

---

## Stage 2: REST APIs with Express (Weeks 5-6)

Backend roadmap **Phase 1**.

**Goal:** own the whole request → response loop. This is the "API" stage.

### 2.1 API and REST concepts

- [ ] What an API is: a contract between a client and a server
- [ ] REST basics: resources, URLs as nouns, methods as verbs
- [ ] Mapping CRUD to HTTP methods
- [ ] Idempotency: GET, PUT and DELETE can be repeated safely, POST cannot
- [ ] Using status codes correctly: 200, 201, 204, 400, 401, 403, 404, 409, 500
- [ ] Where data lives in a request: route params vs query params vs body vs headers
- [ ] API versioning basics (`/v1/...`)

### 2.2 Express core

- [ ] `app`, `express.json()`, `app.get` and `express.Router`
- [ ] Reading the request: `req.params`, `req.query`, `req.body`
- [ ] Sending the response: `res.status().json()`

### 2.3 Middleware

- [ ] The `(req, res, next)` chain and why the order matters
- [ ] A logging middleware
- [ ] A 404 handler for unknown routes

### 2.4 Error handling

- [ ] One central error middleware, rather than `try`/`catch` everywhere
- [ ] Passing async errors on with `next(err)`
- [ ] A custom `AppError` class

### 2.5 Config and project structure

- [ ] `.env` and `dotenv` (never commit `.env`)
- [ ] Splitting code into `routes → controllers → services`

### 2.6 Testing the API by hand

- [ ] Postman or Thunder Client inside VS Code
- [ ] `curl`

**Notes:** [06-apis](2%20Backend/0%20Concepts/06-apis.md), [4 Express Fundamentals](2%20Backend/4%20Express%20Fundamentals/) (notes 0-9 plus Practice), [Commands Cheatsheet](2%20Backend/Commands%20Cheatsheet.md)

**Sources:**

- Read: official Express guide (expressjs.com), "Routing", "Using middleware" and "Error handling"
- Do: The Odin Project's NodeJS course (theodinproject.com). Free, project-based and uses the same stack: Express, PostgreSQL and Prisma
- Watch (Hindi): Piyush Garg's Express and REST API videos
- Read: roadmap.sh/backend, to see where each topic fits in the bigger picture

**Build:** `problems` CRUD with an in-memory array (the Phase 1 checklist).

**Early win:** deploy just `/health` to Railway now, so deploying is not scary in Stage 6.

### Done when

- [ ] All 5 CRUD routes work in Postman
- [ ] Each route returns the correct status code
- [ ] The code is split cleanly across routes, controllers and services

---

## Stage 3: Databases (Weeks 7-9)

Backend roadmap **Phase 2**, the biggest stage.

**Goal:** replace the in-memory array with a real database.

### 3.1 SQL refresher

Already known from LeetCode SQL 50 and the SQL notes, so keep it quick.

- [ ] `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`
- [ ] JOINs; `GROUP BY` and `HAVING`; aggregate functions
- [ ] Constraints: primary key, foreign key, `UNIQUE`, `NOT NULL`
- [ ] Indexes and transactions (ACID)

### 3.2 Data modelling

- [ ] Entities and relationships: 1:1, 1:many and many:many (with a join table)
- [ ] Normalisation basics and when to denormalise
- [ ] Draw the AlgoRift schema on paper as an ER diagram before writing any code

### 3.3 PostgreSQL and Neon

- [ ] Why Postgres
- [ ] What "serverless Postgres" means
- [ ] Connection strings and `DATABASE_URL`

### 3.4 Prisma ORM

- [ ] Defining models and relations in `schema.prisma`
- [ ] `migrate dev` vs `migrate deploy`; `generate`; Prisma Studio
- [ ] CRUD: `create`, `findMany`, `findUnique`, `update`, `delete`
- [ ] `include` and `select`; nested writes
- [ ] `where` filters, `orderBy`, `skip` and `take`
- [ ] Transactions, indexes (`@@index`) and `$queryRaw`
- [ ] The N+1 query problem

**Notes:** [SQL](3%20Database/1%20SQL/), [5 Postgres and Prisma](2%20Backend/5%20Postgres%20and%20Prisma/) (notes 0-8 plus Practice), [05-databases-and-storage](2%20Backend/0%20Concepts/05-databases-and-storage.md)

**Sources:**

- Do: SQLBolt (sqlbolt.com), a quick, interactive SQL refresher
- Read: Prisma docs (prisma.io/docs), "Getting started", plus the Prisma Data Guide on the same site, which explains database concepts in plain language
- Read: Neon's "Getting started" docs
- Do: The Odin Project's NodeJS course, the PostgreSQL and Prisma lessons

**Build:** the AlgoRift data model: Problem, Tag and Submission, with a many:many relation and a 1:many relation (the Phase 2 checklist).

### Done when

- [ ] All CRUD operations save to Neon
- [ ] A problem can be fetched together with its tags and submissions in one query

---

## Stage 4: Auth, Validation and Security (Weeks 10-11)

Backend roadmap **Phase 3**.

**Goal:** the part tutorials skip and real apps get wrong.

### 4.1 Validation

- [ ] Zod schemas for every input
- [ ] A validation middleware
- [ ] Never trust the client, even if the frontend already validates

### 4.2 Passwords

- [ ] Hashing vs encryption
- [ ] bcrypt and salting
- [ ] Never log a password

### 4.3 Auth concepts

- [ ] AuthN (who you are) vs AuthZ (what you are allowed to do)
- [ ] Sessions vs tokens
- [ ] Cookies (`httpOnly`, `secure`, `sameSite`) vs the `Authorization` header

### 4.4 JWT

- [ ] Structure: header.payload.signature
- [ ] Signing and verifying; expiry
- [ ] A JWT is signed, not encrypted, so anyone can read its contents
- [ ] The refresh token idea

### 4.5 Protecting routes

- [ ] An auth middleware that attaches `req.user`
- [ ] Ownership checks, so a user can only change their own data
- [ ] 401 vs 403
- [ ] Roles, such as user vs admin

### 4.6 Security basics

- [ ] CORS, configured explicitly
- [ ] Rate limiting and `helmet`
- [ ] Secrets kept in `.env`
- [ ] Awareness of SQL injection and XSS; the OWASP Top 10

**Notes:** [6 Auth Validation and Security](2%20Backend/6%20Auth%20Validation%20and%20Security/) (notes 0-8 plus Practice), [07-security](2%20Backend/0%20Concepts/07-security.md), [Security](../1-Software-Engineering/4%20Security/0%20Intro.md)

**Sources:**

- Read: zod.dev, the basic usage page
- Read: jwt.io, "Introduction to JSON Web Tokens"
- Read: OWASP Cheat Sheet Series (cheatsheetseries.owasp.org), "Password Storage" and "Authentication"
- Watch: Web Dev Simplified's JWT explainer (YouTube)

**Build:** the Phase 3 checklist: register, log in, protect routes, tie submissions to users.

**Bonus:** add a real backend endpoint to the AI-built promo site, such as a contact form that validates input, saves to the database and is rate-limited.

### Done when

- [ ] Users can register, log in and create their own submissions
- [ ] Touching someone else's data returns 403
- [ ] A missing or invalid token returns 401

---

## Stage 5: API Polish (Week 12)

Backend roadmap **Phase 4**.

### 5.1 Consistency

- [ ] One response envelope for every endpoint, such as `{ data, error }`
- [ ] One error format: `code`, `message` and `details`

### 5.2 Lists

- [ ] Pagination: offset vs cursor
- [ ] Filtering and sorting
- [ ] Always cap `limit`, so no request can ask for everything

### 5.3 Aggregation

- [ ] Build the leaderboard with `groupBy` and `count` in the database, not in JavaScript

### 5.4 Documentation (optional)

- [ ] OpenAPI/Swagger basics
- [ ] A README that explains the API

**Notes:** [7 API Polish](2%20Backend/7%20API%20Polish/)

**Sources:**

- Read: Prisma docs, the "Pagination" and "Aggregation, grouping and summarizing" pages
- Read: learn.openapis.org, the getting-started section

**Build:** the Phase 4 checklist, including `GET /leaderboard`.

### Done when

- [ ] Every endpoint returns the same response shape
- [ ] Lists are paginated, filterable and sortable
- [ ] The leaderboard is computed in the database

---

## Stage 6: Deploy (Week 13)

Backend roadmap **Phase 5**.

### 6.1 Where backends run

- [ ] PaaS (Railway) vs VPS vs serverless vs containers

### 6.2 Production build

- [ ] `tsc` → run `node dist/index.js`
- [ ] Never run `tsx` in production

### 6.3 Production config

- [ ] Environment variables and secrets set in the platform dashboard
- [ ] `prisma migrate deploy` (not `migrate dev`)
- [ ] CORS set to allow the frontend's domain

### 6.4 Running it

- [ ] Reading production logs
- [ ] Health checks
- [ ] Fixing the first real deploy bug

**Notes:** [8 Deploy](2%20Backend/8%20Deploy/)

**Sources:** Railway docs (docs.railway.com), "Quick Start"

### Done when

- [ ] The API is live on a public URL
- [ ] The link is on the GitHub profile

---

## Stage 7: Frontend on Top of the API (Weeks 14-18)

**Why the frontend comes now:** with a working API, it is clear what the UI is talking to. Learn React and Next.js properly by building AlgoRift's frontend against the API.

**Full frontend checklist:** the [Frontend Learning Plan](Frontend%20Learning%20Plan.md) covers every frontend topic from HTML onwards, marks what your notes already cover and shows when to revise each part.

### 7.1 Filling CSS layout gaps

- [ ] Flexbox and Grid
- [ ] Responsive design, `rem` and `clamp()`

**Sources:** Flexbox Froggy and Grid Garden (both are easy games); Kevin Powell on YouTube

### 7.2 React, properly this time

- [ ] Components and props; state and events
- [ ] Conditional rendering; lists and keys
- [ ] Controlled forms
- [ ] `useEffect` and when _not_ to use it
- [ ] Lifting state up; custom hooks; Context

**Source:** react.dev/learn. Read the whole "Learn React" section; it is the best React resource there is.

### 7.3 TypeScript in React

- [ ] Typing props, state, events and API responses
- [ ] Reusing the types written for the backend

### 7.4 Talking to the API

- [ ] `fetch` with loading, error and empty states
- [ ] TanStack Query: caching, refetching and mutations
- [ ] The API URL stored in an environment variable
- [ ] How to read a CORS error

### 7.5 Auth on the frontend

- [ ] A login form
- [ ] Where to keep the token (an `httpOnly` cookie vs memory vs `localStorage`) and the trade-offs of each
- [ ] Sending the `Authorization` header
- [ ] Protected pages and logout

### 7.6 Forms

- [ ] React Hook Form plus Zod, reusing the backend schemas

### 7.7 Next.js App Router

- [ ] File-based routing and layouts
- [ ] Server vs client components
- [ ] Data fetching, plus the `loading` and `error` files
- [ ] Route handlers, middleware and environment variables

**Source:** nextjs.org/learn, the free official course (builds a dashboard)

### 7.8 Styling

- [ ] Tailwind
- [ ] shadcn/ui components (ui.shadcn.com)

### 7.9 Deploy

- [ ] The frontend on Vercel, talking to the API on Railway

**Notes:** [5 React JS](1%20Frontend/5%20React%20JS/), [6 Next JS](1%20Frontend/6%20Next%20JS/), [7 Debugging](1%20Frontend/7%20Debugging/0%20Intro.md)

**Pages to build:**

- [ ] Problems list, paginated and filterable
- [ ] Problem detail, with a submit button
- [ ] Register and login
- [ ] My submissions
- [ ] Leaderboard

### Done when

- [ ] The full stack is live: browser → Vercel → Railway → Neon

---

## Stage 8: Production Skills (Weeks 19-23)

Backend roadmap **Phase 6**, plus the DevOps folders.

### 8.1 Testing

- [ ] Unit tests for services (Vitest)
- [ ] API integration tests (Supertest)
- [ ] Component tests (React Testing Library)
- [ ] One end-to-end test (Playwright)

**Sources:** vitest.dev, testing-library.com and playwright.dev

### 8.2 Docker

- [ ] A `Dockerfile`; images vs containers
- [ ] `docker compose` to run the API, Postgres and Redis together locally

**Sources:** Docker docs, "Get started"; TechWorld with Nana's Docker tutorial (YouTube)

### 8.3 CI/CD

- [ ] A GitHub Actions workflow that runs lint, tests and the build on every PR
- [ ] Automatic deployment

**Source:** GitHub Actions docs, quickstart

### 8.4 Caching and background jobs

- [ ] A Redis cache for the leaderboard, with an expiry time
- [ ] A BullMQ queue for processing submissions

**Sources:** Redis University (university.redis.io), free; BullMQ docs

### 8.5 Logs and monitoring

- [ ] Structured logs with `pino`
- [ ] Error tracking with Sentry's free tier

### 8.6 Linux and servers

- [ ] SSH and processes
- [ ] Nginx as a reverse proxy

**Notes:** [9 Advanced Topics](2%20Backend/9%20Advanced%20Topics/), [11 Debugging](2%20Backend/11%20Debugging/0%20Intro.md), [Testing and Quality](../1-Software-Engineering/3%20Testing%20and%20Quality/0%20Intro.md), [Linux and Servers](../5-DevOps-and-Cloud/1%20Linux%20and%20Servers/0%20Intro.md), [CI-CD](../5-DevOps-and-Cloud/3%20CI-CD/0%20Intro.md), [Containers and Orchestration](../5-DevOps-and-Cloud/4%20Containers%20and%20Orchestration/0%20Intro.md), [Observability](../5-DevOps-and-Cloud/6%20Observability/0%20Intro.md)

---

## Stage 9: Keep Going (After or Alongside)

- [ ] **System design:** fill in the HLD and LLD folders ([System Design](../1-Software-Engineering/1%20System%20Design/0%20Basics.md))
    - Sources: ByteByteGo (YouTube); "System Design Primer" (GitHub, donnemartin)
    - For backend depth: Hussein Nasser (YouTube)
- [ ] **AI engineering:** add an "AI hint" feature to AlgoRift ([AI Engineering](../6-AI-Engineering/0%20Intro.md))
    - Call the LLM from the **backend** only, keep the API key on the server and rate-limit it
- [ ] **Cloud:** move AlgoRift from Railway to AWS: ECS or EC2, RDS, S3 ([Cloud](../5-DevOps-and-Cloud/2%20Cloud/0%20Intro.md))
- [ ] **TPM habit:** before each stage, write a one-page spec covering the goal, scope, risks and "done when" ([Product and Program Management](../7-Product-and-Program-Management/0%20Intro.md))
- [ ] **DSA:** 3-4 problems a week, to stay ready for interviews
