# Toy Choir TV — Project Implementation Summary

## Project overview

Toy Choir TV is a responsive music-learning web application built with React,
TypeScript, and Vite. Its API uses Python and FastAPI, with Firebase
Authentication for identity and Cloud Firestore for application data.

The application is a university prototype. Booking payments and subscriptions
are simulated; it does not collect card details or process real payments.

## Implemented features

### Accounts and access

- Parent sign-up and sign-in use Firebase Authentication.
- Student accounts are separate from parent accounts and are created through
  parent-issued activation invitations.
- Students can sign in with their Student ID or username and password.
- Protected API requests verify Firebase ID tokens. Backend role and
  parent-to-learner checks enforce access; frontend role checks are not the
  only authorization control.
- Parents can create, view, edit, activate, and deactivate linked learner
  profiles. They can also manage student invitations and private learner
  profile pictures.

### Parent subscriptions

- Free, Standard, and Premium plans are defined centrally by the backend.
- Parents can select, change, or cancel simulated subscriptions.
- Firestore stores the selected plan, status, timestamps, and plan limits.
- Backend checks enforce learner, learning-level, and monthly practice limits.
- No payment method or recurring charge is involved.

### Scheduled sessions and bookings

- An administrator with the `admin` role can publish upcoming music sessions
  with a title, venue, date/time, duration, capacity, and price.
- Parents can browse available sessions, select a linked learner, and confirm
  a simulated checkout.
- Booking creation validates the learner and session on the backend, writes a
  Firestore booking, and reserves a place transactionally.
- Parents can view booking history and cancel eligible future bookings.
  Cancellation releases the reserved place.
- The parent bookings page refreshes its session and booking data
  automatically.
- Students have a **My Sessions** page and a dashboard preview. The student
  bookings API returns only bookings for that student's linked learner profile.
  The page shows session details, status, price, and simulated-payment
  information, and refreshes automatically.

### Student lessons and practice

- My Lessons lists published lessons and uses backend authorization for access.
- The currently published catalog contains eight Level 1 lessons. Levels 2–4
  remain unpublished.
- Students can mark lessons complete. Completion is stored in Firestore,
  updated transactionally, and does not double-count repeated requests.
- The dashboard and progress page use saved lesson completion data.
- The practice page can record a simulated submission against the family's
  monthly plan allowance. It does not record or upload audio.

### Frontend areas

- Public landing, parent sign-up/sign-in, password recovery, and student
  activation/sign-in pages.
- Student dashboard, My Sessions, My Lessons, lesson details, My Practice,
  My Progress, and My Profile.
- Parent dashboard, learner management, bookings, subscriptions, and settings.
- Administrator sign-in and a single session-publishing dashboard.
- Teacher dashboard, learners, reviews, sessions, lesson plans, learner needs,
  and incident pages.
- Responsive layouts and shared UI components are used across the application.

## Prototype limitations

- Lesson videos are placeholders. The lesson text and curriculum are prototype
  content, and Levels 2–4 are not published.
- Practice submissions are simulated; no audio is captured or uploaded.
  Previous practice entries and teacher feedback shown in the UI are examples.
  The student Practice page includes a sample AI feedback preview for pitch and
  rhythm; it does not analyze audio or send data to an AI service.
- Teacher pages, including attendance and review interactions, are not
  connected to persistent teacher APIs; some actions are browser-local demos.
- The admin workflow currently publishes sessions; it is not a full session
  editing or cancellation console.
- Student profile preferences and some dashboard content remain demo-only.
- Subscription plan prices are formatted as USD in the frontend while the
  backend plan definitions retain GBP. Published session prices use AUD.
- No real payment processing, recurring billing, or payment-card storage is
  implemented.

## Main API data

- Parent learner records: `users/{parentUid}/children/{learnerId}`
- Parent bookings: `users/{parentUid}/bookings/{bookingId}`
- Simulated subscriptions: `subscriptions/{parentUid}`
- Student lesson completion: the linked learner's
  `lessonProgress/{lessonId}` subcollection
- Published sessions: `sessions/{sessionId}`

The backend derives parent and student identities from verified tokens and
linked account records rather than trusting IDs supplied by the frontend.

## Local development

Run the frontend from the `frontend` directory:

```sh
npm install
npm run dev
```

Run the backend from the repository root after setting up its virtual
environment and Firebase configuration:

```sh
backend/.venv/bin/python -m uvicorn app.main:app --app-dir backend --reload --host 127.0.0.1 --port 8000
```

The frontend defaults to the local API at `http://127.0.0.1:8000`. Set
`VITE_API_BASE_URL` when using a different API origin. See
[backend/README.md](./backend/README.md) for backend environment setup and API
details. Never commit Firebase service-account credentials.

## Current verification

- `cd frontend && npm run build` passes TypeScript and creates a Vite production
  build. Vite reports a non-blocking large-chunk warning.
- Backend API tests exist, but were not run as part of this summary.
