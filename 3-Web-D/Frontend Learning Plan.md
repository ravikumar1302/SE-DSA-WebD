# Frontend Learning Plan

A complete frontend checklist from the basics, built from what the notes in [1 Frontend](1%20Frontend/) already cover. Use it in two ways:

- **See what is left:** every topic has a status mark.
- **Revise from the start:** go top to bottom and tick each topic as you revise it.

This plan sits alongside the [Full-Stack Learning Plan](Full-Stack%20Learning%20Plan.md). It does not add a separate timeline: each stage below says when it happens in that plan.

## Status legend

| Mark | Meaning | What to do |
|---|---|---|
| ✅ | Covered in your notes | Revise the note |
| 🟡 | Mentioned but thin | Learn it properly, then expand the note |
| 🆕 | Not in your notes yet | Learn it and write a new note |

When you finish a 🟡 or 🆕 item, update or create the note, then change its mark to ✅. That keeps this file an accurate picture of what is left.

## Biggest gaps

1. **CSS layout:** Flexbox and Grid have no proper notes. Positioning, responsive design and units are one-line bullets.
2. **JavaScript functions, async and OOP:** closures, the event loop, promises and prototypes are listed in your Theory note but not explained. `this`, array methods, modules and classes are missing.
3. **Browser JavaScript:** events (bubbling and delegation), creating elements and timers are missing.
4. **React beyond the basics:** forms, routing, data fetching with TanStack Query, global state and error boundaries.
5. **Next.js App Router:** your [5 Basics](1%20Frontend/6%20Next%20JS/5%20Basics.md) note teaches data fetching the older Pages Router way (`getServerSideProps`, `getStaticPaths`). The App Router equivalents need notes.
6. **Quality:** testing, accessibility and frontend security have no notes yet.

**Already strong:** HTML tags and forms; JS execution context, hoisting and scope; React hooks (`useState`, `useEffect`, Context); why and how to set up Next.js; Debugging (12 notes).

## When each stage happens

| Stage | Topic | When, in the Full-Stack plan |
|---|---|---|
| F1 | HTML | Light revision, 1 evening a week during Stages 0-6 |
| F2 | CSS | Revision during Stages 0-6; layout gaps in week 1 of Stage 7 |
| F3 | CSS tools | Stage 7 |
| F4 | JavaScript: the language | Stage 0.2 (same topics, so do them once) |
| F5 | JavaScript in the browser | Light revision during Stages 0-6 |
| F6 | TypeScript for React | Stage 1.2, then Stage 7 |
| F7 | React fundamentals | Stage 7 |
| F8 | React routing, data, state and forms | Stage 7 |
| F9 | Next.js App Router | Stage 7 |
| F10 | Debugging | Whenever you hit a bug |
| F11 | Quality: testing, accessibility, performance, security and SEO | Stage 8 |
| F12 | Tooling and deploy | Stages 7 and 8 |

## Progress tracker

- [ ] F1: HTML
- [ ] F2: CSS
- [ ] F3: CSS tools
- [ ] F4: JavaScript, the language
- [ ] F5: JavaScript in the browser
- [ ] F6: TypeScript for React
- [ ] F7: React fundamentals
- [ ] F8: React routing, data, state and forms
- [ ] F9: Next.js App Router
- [ ] F10: Debugging
- [ ] F11: Quality
- [ ] F12: Tooling and deploy

---

## F1: HTML

**Notes:** [1 HTML](1%20Frontend/1%20HTML/1%20Imp%20Points.md) (5 notes)

### 1.1 Document basics

- [ ] ✅ Boilerplate: `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>`
- [ ] ✅ `<meta charset>` and the viewport meta tag
- [ ] ✅ Attributes, comments, case-insensitivity and white space collapsing
- [ ] ✅ Block vs inline elements; `<div>` and `<span>`
- [ ] ✅ Absolute vs relative URLs

### 1.2 Content

- [ ] ✅ Headings and paragraphs (one `<h1>` per page)
- [ ] ✅ Text tags: `<strong>` vs `<b>`, quotes, `<abbr>`, `<sup>`, `<br>`, `<hr>`
- [ ] ✅ Links: other pages, same-page sections, `target` and `mailto`
- [ ] ✅ Images: `alt`, sizing, `<figure>` and `<figcaption>`
- [ ] ✅ Lists and tables
- [ ] 🟡 Video and audio
- [ ] 🆕 Responsive images: `srcset` and `<picture>`
- [ ] 🆕 `<iframe>` embeds

### 1.3 Semantic HTML

- [ ] ✅ `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`
- [ ] ✅ Semantic vs non-semantic vs structural tags

### 1.4 Forms

- [ ] ✅ `<form>`, `action` and `method`
- [ ] ✅ Input types, `<label>`, `<select>`, `<textarea>`, `<button>`
- [ ] ✅ Built-in validation: `required`, `pattern`, `minlength`

### 1.5 Accessibility

- [ ] 🟡 `alt` text
- [ ] 🆕 Labels tied to inputs, landmarks and heading order
- [ ] 🆕 Keyboard navigation and focus
- [ ] 🆕 ARIA basics and when not to use ARIA

### 1.6 SEO basics

- [ ] ✅ `<title>`, meta description and `noindex`
- [ ] 🆕 Open Graph tags for link previews

**Sources:**

- Read: web.dev "Learn HTML" (web.dev/learn/html), a free structured course
- Read: MDN "Learn web development" (developer.mozilla.org), the HTML modules
- Read: web.dev "Learn Accessibility" (web.dev/learn/accessibility)

**Practice:** hand-code one page of your promo site with no AI and no framework: a semantic layout, a contact form and accessible labels.

### Done when

- [ ] You can build a semantic, accessible page with a working form from a blank file

---

## F2: CSS

**Notes:** [2 CSS](1%20Frontend/2%20CSS/2%20Basic.md) (5 notes)

### 2.1 Basics

- [ ] ✅ Syntax and rule sets; inline vs internal vs external CSS
- [ ] ✅ Colours, backgrounds, text, fonts and borders
- [ ] ✅ CSS vs CSS3

### 2.2 Selectors and the cascade

- [ ] ✅ Universal, type, class and ID selectors; grouping and nesting
- [ ] ✅ Pseudo-classes and pseudo-elements
- [ ] 🆕 Attribute selectors and combinators (`>`, `+`, `~`)
- [ ] 🆕 Specificity, the cascade and inheritance (why a style "does not apply")

### 2.3 Box model

- [ ] ✅ Margin, border, padding and content
- [ ] 🆕 `box-sizing: border-box`
- [ ] 🟡 Margin collapsing (only in the Debugging note)

### 2.4 Display and positioning

- [ ] 🟡 `display`: block, inline, inline-block, none
- [ ] 🟡 `position`: static, relative, absolute, fixed, sticky
- [ ] 🟡 `z-index` and stacking (only in the Debugging note)
- [ ] 🆕 `overflow`

### 2.5 Flexbox

- [ ] 🟡 Main axis vs cross axis; `justify-content` and `align-items`
- [ ] 🆕 `flex-direction`, `flex-wrap` and `gap`
- [ ] 🆕 `flex-grow`, `flex-shrink` and `flex-basis`
- [ ] 🆕 Common layouts: navbar, centring, equal-height cards

### 2.6 Grid

- [ ] 🆕 `grid-template-columns` and rows, the `fr` unit, `repeat()` and `minmax()`
- [ ] 🆕 `gap`, placing items and `grid-template-areas`
- [ ] 🆕 Responsive grids with `auto-fit` and `minmax()`
- [ ] 🆕 Flexbox vs Grid: when to use which

### 2.7 Responsive design

- [ ] 🟡 Media queries
- [ ] 🆕 Mobile-first approach
- [ ] 🆕 Units: `px`, `%`, `em`, `rem`, `vw` and `vh`
- [ ] 🆕 `clamp()`, `min()` and `max()` for fluid sizing

### 2.8 Modern CSS

- [ ] 🆕 Custom properties (CSS variables)
- [ ] 🟡 Transitions, transforms and animations (`@keyframes`)
- [ ] 🆕 Native CSS nesting and container queries

**Sources:**

- Read: web.dev "Learn CSS" (web.dev/learn/css), a free structured course
- Read: CSS-Tricks "A Complete Guide to Flexbox" and "A Complete Guide to CSS Grid" (css-tricks.com)
- Read: Josh W. Comeau "An Interactive Guide to Flexbox" (joshwcomeau.com)
- Do: Flexbox Froggy and Grid Garden (both are easy games)
- Watch: Kevin Powell (YouTube)

**Practice:** build these without a framework: a navbar, a responsive card grid and a full page layout (header, sidebar, content, footer) that works on mobile.

### Done when

- [ ] You can build any common layout with Flexbox or Grid without searching
- [ ] You can explain why a style is or is not being applied

---

## F3: CSS Tools

**Notes:** [Tailwind CSS](1%20Frontend/3%20Tailwind%20and%20Bootstrap/2%20Tailwind%20CSS.md), [Bootstrap vs Tailwind](1%20Frontend/3%20Tailwind%20and%20Bootstrap/3%20Bootstrap%20vs%20Tailwind.md), [SCSS](1%20Frontend/2%20CSS/5%20SCSS.md)

### 3.1 Tailwind CSS

- [ ] ✅ The utility-first idea; pros and cons
- [ ] 🆕 Spacing, colour, typography and layout utilities
- [ ] 🆕 Responsive prefixes (`sm:`, `md:`, `lg:`) and state variants (`hover:`, `focus:`)
- [ ] 🆕 Dark mode
- [ ] 🆕 Theme customisation and `@apply` (used sparingly)

### 3.2 Component libraries

- [ ] 🆕 shadcn/ui (built on Radix): components copied into your own code
- [ ] 🆕 When a UI kit helps and when it gets in the way

### 3.3 SCSS

- [ ] ✅ Variables and nesting
- [ ] 🟡 Mixins, partials and `@use`

### 3.4 Other approaches

- [ ] ✅ Bootstrap and Bootstrap vs Tailwind
- [ ] 🆕 CSS Modules (scoped CSS in React and Next.js)

**Sources:**

- Read: tailwindcss.com/docs, the "Core concepts" section
- Read: ui.shadcn.com docs
- Read: sass-lang.com/guide

---

## F4: JavaScript, the Language

Same topics as Full-Stack Stage 0.2, so do them once.

**Notes:** [2 Theory](1%20Frontend/4%20JavaScript/2%20Theory.md), [3 Theory Part-2](1%20Frontend/4%20JavaScript/3%20Theory%20Part-2.md), [5 Tags](1%20Frontend/4%20JavaScript/5%20Tags.md)

### 4.1 Basics

- [ ] ✅ Primitive data types, `typeof` and type conversion
- [ ] ✅ Weak typing
- [ ] 🆕 `==` vs `===`; truthy and falsy values
- [ ] 🆕 Newer operators: `??`, `?.` and logical assignment

### 4.2 How JavaScript runs

- [ ] ✅ Execution context and the call stack
- [ ] ✅ Hoisting
- [ ] ✅ Scope chain and lexical environment
- [ ] ✅ `var` vs `let` vs `const`; the temporal dead zone
- [ ] ✅ Block scope and shadowing

### 4.3 Functions

- [ ] 🟡 Declarations vs expressions vs arrow functions
- [ ] 🆕 Callbacks and higher-order functions
- [ ] 🟡 Closures (listed in your notes, not explained)
- [ ] 🆕 `this`, plus `call`, `apply` and `bind`

### 4.4 Objects and arrays

- [ ] 🆕 Object literals, shorthand properties and computed keys
- [ ] 🟡 Destructuring, spread and rest
- [ ] 🆕 Array methods: `map`, `filter`, `reduce`, `find`, `some`, `every`, `sort`
- [ ] 🆕 JSON: `JSON.parse` and `JSON.stringify`
- [ ] 🆕 Shallow copy vs deep copy

### 4.5 OOP in JavaScript

- [ ] 🟡 Prototypes and the prototype chain (listed, not explained)
- [ ] 🆕 Classes, constructors and inheritance

### 4.6 Async JavaScript

- [ ] 🟡 The event loop: task queue vs microtask queue (listed, not explained)
- [ ] 🆕 Callbacks → promises → `async`/`await`
- [ ] 🆕 `Promise.all`, `Promise.allSettled` and `Promise.race`
- [ ] 🆕 Error handling: `try`/`catch`/`finally` and custom errors

### 4.7 Modules

- [ ] 🆕 ES modules: named vs default exports

**Sources:**

- Read: javascript.info, Part 1 (The JavaScript language)
- Watch: Akshay Saini, "Namaste JavaScript" (YouTube)
- Read: MDN "JavaScript Guide" (developer.mozilla.org)

**Practice:** write your own `map`, `filter` and `debounce`; write a promise-based `sleep()`; predict the output of 10 event-loop puzzles before running them.

### Done when

- [ ] You can explain closures, `this` and the event loop with your own code examples

---

## F5: JavaScript in the Browser

**Notes:** [4 DOM](1%20Frontend/4%20JavaScript/4%20DOM.md), [6 Practical JS](1%20Frontend/4%20JavaScript/6%20Practical%20JS.md), [HTML DOM](1%20Frontend/1%20HTML/5%20DOM.md)

### 5.1 The DOM

- [ ] ✅ The DOM tree and why it exists
- [ ] ✅ Selecting elements; changing content, attributes and styles
- [ ] 🆕 Creating, inserting and removing elements
- [ ] 🆕 `classList` and data attributes

### 5.2 Events

- [ ] 🟡 `addEventListener` and click events
- [ ] 🆕 The event object and `preventDefault`
- [ ] 🆕 Bubbling vs capturing; event delegation
- [ ] 🆕 Handling form submit and input events

### 5.3 Browser APIs

- [ ] 🟡 `localStorage` and `sessionStorage`
- [ ] 🟡 `fetch` with loading and error states (in your React notes)
- [ ] 🆕 Timers: `setTimeout` and `setInterval`
- [ ] 🆕 Debounce and throttle
- [ ] 🆕 URLs and query params: `URL` and `URLSearchParams`

### 5.4 How the browser renders a page

- [ ] 🆕 Critical rendering path: DOM, CSSOM, render tree, layout, paint
- [ ] 🆕 Reflow vs repaint
- [ ] 🆕 `<script>` with `defer` vs `async`

**Sources:**

- Read: javascript.info, Part 2 (Browser: Document, Events, Interfaces)
- Read: MDN, "Critical rendering path"

**Practice:**

- ✅ Already built: Tic Tac Toe, Stone Paper Scissors and Currency Converter (in `5 Projects`)
- Next: a to-do app saved in `localStorage` and a search box that calls a public API with debounce

### Done when

- [ ] You can build a small interactive app in plain JavaScript, with no framework

---

## F6: TypeScript for React

**Notes:** [3 TypeScript](2%20Backend/3%20TypeScript/0%20Intro.md) (shared with the backend)

- [ ] ✅ TypeScript basics
- [ ] 🆕 Typing props and `children`
- [ ] 🆕 Typing state, refs and events
- [ ] 🆕 Typing API responses; sharing types with the backend
- [ ] 🆕 Generic components (light)

**Sources:**

- Read: react.dev, "Using TypeScript"
- Read: React TypeScript Cheatsheets (react-typescript-cheatsheet.netlify.app)

---

## F7: React Fundamentals

**Notes:** [5 React JS](1%20Frontend/5%20React%20JS/1%20Basics.md) (13 notes plus Interview Questions)

### 7.1 Setup

- [ ] ✅ CRA vs Vite (use Vite)
- [ ] ✅ React vs Next.js; library vs framework

### 7.2 Components and JSX

- [ ] ✅ JSX rules and function components
- [ ] ✅ Props and how components communicate
- [ ] ✅ Stateless vs stateful components
- [ ] 🆕 `children` and composition

### 7.3 State

- [ ] ✅ `useState` and the rules of hooks
- [ ] 🟡 Updating objects and arrays immutably
- [ ] 🆕 Lifting state up; "thinking in React"

### 7.4 Rendering

- [ ] 🟡 Conditional rendering
- [ ] 🟡 Lists and keys
- [ ] ✅ Virtual DOM, reconciliation and the diff algorithm

### 7.5 Events and forms

- [ ] 🟡 Event handlers and synthetic events
- [ ] 🆕 Controlled vs uncontrolled inputs

### 7.6 Effects

- [ ] ✅ `useEffect`, the dependency array and cleanup
- [ ] 🆕 "You might not need an effect"

### 7.7 More hooks

- [ ] ✅ `useContext`, `useRef` and `useReducer`
- [ ] ✅ Context API
- [ ] 🟡 Custom hooks (the note is 5 lines)

**Source:** react.dev/learn: "Describing the UI", "Adding Interactivity", "Managing State" and "Escape Hatches"

**Practice:** rebuild one of your plain-JS mini projects in React.

### Done when

- [ ] You can answer every question in [Interview Questions](1%20Frontend/5%20React%20JS/Interview%20Questions.md) in your own words

---

## F8: React Routing, Data, State and Forms

### 8.1 Routing

- [ ] ✅ React Router basics: `BrowserRouter`, `Routes`, `Route`, `Link`, `useParams`
- [ ] 🆕 Nested routes and layouts (`Outlet`)
- [ ] 🆕 Protected routes and redirects

### 8.2 Data fetching

- [ ] ✅ `fetch` in React with loading and error states
- [ ] 🆕 TanStack Query: queries, mutations, caching and invalidation

### 8.3 Global state

- [ ] 🆕 When you need global state (and when Context is enough)
- [ ] 🆕 Zustand (simple)
- [ ] 🆕 Redux Toolkit (common in large companies and in interviews)

### 8.4 Forms

- [ ] 🆕 React Hook Form with Zod validation

### 8.5 Performance

- [ ] ✅ `React.memo`
- [ ] 🟡 `useMemo` and `useCallback`
- [ ] ✅ Measuring with the Profiler
- [ ] 🆕 Code splitting with `lazy` and `Suspense`

### 8.6 Errors

- [ ] 🆕 Error boundaries

**Notes:** [9 React Router](1%20Frontend/5%20React%20JS/9%20React%20Router.md), [7 Fetch API](1%20Frontend/5%20React%20JS/7%20Fetch%20API.md), [10 React Memo](1%20Frontend/5%20React%20JS/10%20React%20Memo.md)

**Sources:**

- Read: reactrouter.com docs
- Read: tanstack.com/query, "Overview" and "Quick Start"
- Read: Zustand docs; Redux Toolkit "Quick Start" (redux-toolkit.js.org)
- Read: react-hook-form.com, "Get Started"

---

## F9: Next.js App Router

**Notes:** [6 Next JS](1%20Frontend/6%20Next%20JS/0%20Intro.md) (9 notes)

### 9.1 Why Next.js

- [ ] ✅ What it is, why not CRA or Vite and when to say no

### 9.2 Setup and structure

- [ ] ✅ Installing; the post-setup checklist; ESLint and Prettier
- [ ] ✅ Project folder structure; CRA vs Vite vs Next.js

### 9.3 Routing

- [ ] ✅ File-based routing and layouts
- [ ] 🟡 Dynamic routes (your note shows the Pages Router `[id].js` style)
- [ ] 🆕 `loading.tsx`, `error.tsx` and `not-found.tsx`
- [ ] 🆕 Route groups

### 9.4 Rendering

- [ ] ✅ SSR vs SSG vs CSR concepts
- [ ] 🟡 Server vs client components (`"use client"`)
- [ ] 🆕 Streaming with Suspense

### 9.5 Data

- [ ] 🟡 Data fetching the App Router way (`fetch` in server components), replacing `getServerSideProps` and `getStaticPaths` in your [5 Basics](1%20Frontend/6%20Next%20JS/5%20Basics.md) note
- [ ] 🟡 Caching and revalidation
- [ ] 🟡 Server Actions
- [ ] ✅ Route handlers (API routes)

### 9.6 Other features

- [ ] ✅ `next/image`
- [ ] ✅ `next/font`
- [ ] ✅ Metadata
- [ ] ✅ Environment variables
- [ ] 🟡 Middleware

**Sources:**

- Do: nextjs.org/learn, the free official course
- Read: Next.js docs (nextjs.org/docs), the App Router section
- Watch (Hindi): Piyush Garg's Next.js playlist (in [0 Resources](0%20Resources.md))

### Done when

- [ ] The AlgoRift frontend (Full-Stack Stage 7) runs on the App Router

---

## F10: Debugging

**Notes:** [7 Debugging](1%20Frontend/7%20Debugging/0%20Intro.md) (12 notes plus Practice)

- [ ] ✅ DevTools, the console and breakpoints
- [ ] ✅ Reading errors and stack traces
- [ ] ✅ Network tab, CSS and layout debugging
- [ ] ✅ React DevTools and common React bugs
- [ ] ✅ Next.js debugging (hydration, server vs client)
- [ ] ✅ Performance and memory debugging
- [ ] ✅ Debugging mindset

Already strong. Revise the matching note whenever a bug appears. Do the [Practice](1%20Frontend/7%20Debugging/Practice.md) exercises once.

---

## F11: Quality

### 11.1 Testing

- [ ] 🆕 Unit tests with Vitest
- [ ] 🆕 Component tests with React Testing Library
- [ ] 🆕 Mocking API calls with MSW
- [ ] 🆕 End-to-end tests with Playwright

### 11.2 Accessibility

- [ ] 🆕 Semantic HTML first, ARIA second
- [ ] 🆕 Keyboard navigation, focus states and colour contrast
- [ ] 🆕 Checking with Lighthouse and axe DevTools

### 11.3 Performance

- [ ] 🟡 Core Web Vitals: LCP, INP and CLS (Lighthouse is in your Debugging notes)
- [ ] 🆕 Lazy loading, image optimisation and bundle size

### 11.4 Security

- [ ] 🆕 XSS: why React escapes output and the risk of `dangerouslySetInnerHTML`
- [ ] 🆕 Content Security Policy (CSP)
- [ ] 🆕 Safe token storage (see Full-Stack Stage 7.5)
- [ ] 🟡 CORS errors from the frontend side (in your Network Tab note)

### 11.5 SEO

- [ ] 🟡 Metadata, `sitemap.xml` and `robots.txt`
- [ ] 🆕 Open Graph images

**Sources:**

- Read: testing-library.com, playwright.dev and mswjs.io
- Read: web.dev "Learn Accessibility" and "Learn Performance"
- Read: OWASP "Cross Site Scripting Prevention Cheat Sheet" (cheatsheetseries.owasp.org)

---

## F12: Tooling and Deploy

- [ ] 🟡 npm vs pnpm; `package.json` scripts
- [ ] ✅ Vite
- [ ] ✅ ESLint and Prettier
- [ ] ✅ Environment variables
- [ ] 🟡 Deploying to Vercel or Netlify
- [ ] 🆕 GitHub Actions: lint, test and build on every PR

**Sources:**

- Read: vercel.com/docs, "Getting started"
- Read: GitHub Actions docs, quickstart
