# EduPath Navigator

> **Final Year Capstone Project** — An AI-powered career guidance, college discovery, and academic roadmap platform built to help students (Class 10, Class 12, and undergraduates) and parents make informed education and career decisions.

---

## Overview

**EduPath Navigator** bridges the gap between student ambition and career awareness. Instead of fragmented portals and generic advice, it provides a unified, multilingual advisor that combines **RIASEC-based aptitude assessments**, **Google Genkit AI recommendations**, **interactive course-to-career flowcharts**, **nearby government college discovery**, and **admission/scholarship timeline tracking**.

---

## Key Features

- **Adaptive Aptitude & RIASEC Quiz**
  - Tailored assessments for Class 10, Class 12, and Parents (`src/lib/quiz/`, `src/components/quiz/`).
  - AI-powered stream and career path recommendations using Google Genkit (`src/ai/flows/`).
- **AI Career Advisor & Student Chatbot**
  - Interactive conversational guidance (`src/components/chat/`, `src/ai/flows/chat-with-student.ts`) for exploring degrees, exams, and career trajectories.
- **Interactive Career Flow & Roadmaps**
  - Visual degree → exam → job flowcharts built with `@xyflow/react` and `dagre` (`src/components/career-flow/`).
  - Personalized learning roadmaps, yearly timelines, monthly planner, skill-gap tracker, Plan B selector, and PDF export (`jspdf`, `html2canvas`).
- **Government College & Exam Directory**
  - Location-aware college finder with interactive maps (`leaflet`, `react-leaflet`).
  - Government exam calendar, job roles, and admission/scholarship deadline alerts (`src/components/government/`, `src/app/[locale]/(app)/timeline/`).
- **Financial Planning Tools**
  - Scholarship matcher, fee comparison tool, college cost calculator, and education loan EMI calculator (`src/components/financial/`).
- **Parent Zone**
  - Dedicated parent onboarding, parent quiz, guidance score, and child progress overview (`src/app/[locale]/(app)/parent-zone/`).
- **Multilingual & PWA Support**
  - Localized via `next-intl` in **6 languages**: English (`en`), Hindi (`hi`), Kannada (`kn`), Malayalam (`ml`), Punjabi (`pa`), and Telugu (`te`).
  - Installable Progressive Web App via `@ducanh2912/next-pwa`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 15 (App Router, Turbopack), React 18, TypeScript |
| **Styling & UI** | Tailwind CSS, Radix UI, Lucide Icons, Framer Motion |
| **AI / LLM** | Google Genkit (`genkit`, `@genkit-ai/googleai`, `@genkit-ai/next`) |
| **Backend & Auth** | Firebase (Authentication, Firestore) |
| **Visualization & Maps** | React Flow (`@xyflow/react`), Dagre, Recharts, Leaflet (`react-leaflet`) |
| **i18n & PWA** | `next-intl`, `@ducanh2912/next-pwa` |
| **Forms & Validation** | React Hook Form, Zod |

---

## Getting Started

### Prerequisites

- **Node.js** 20+ and **npm**
- A **Firebase** project (with Auth and Firestore enabled)
- A **Google Gemini API key** for Genkit AI flows

### 1. Clone the repository

```bash
git clone https://github.com/Rajj-c/Capstone.git
cd Capstone
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the root directory and add your credentials:

```env
GEMINI_API_KEY=your_gemini_api_key

NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=your_measurement_id
```

### 4. Run the development server

```bash
npm run dev
```

The app will be available at `http://localhost:9002`.

To run the Genkit AI developer UI alongside the app:

```bash
npm run genkit:dev
```

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Next.js dev server with Turbopack on port `9002` |
| `npm run genkit:dev` | Start Genkit developer UI (`src/ai/dev.ts`) |
| `npm run genkit:watch` | Start Genkit developer UI in watch mode |
| `npm run build` | Build the production application |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint via Next.js |
| `npm run typecheck` | Run TypeScript type checking (`tsc --noEmit`) |

---

## Project Structure

```text
├── src/
│   ├── ai/                 # Genkit setup & AI flows (career, quiz, chat, colleges)
│   ├── app/
│   │   ├── [locale]/       # Localized routes (dashboard, quiz, colleges, career-flow, etc.)
│   │   └── actions/        # Next.js Server Actions
│   ├── components/         # UI & feature modules (roadmap, financial, government, landing, etc.)
│   ├── hooks/              # Custom React hooks (auth, chat, geolocation, toast)
│   ├── i18n/               # next-intl configuration
│   └── lib/                # Quiz engines, RIASEC scoring, Firebase client, datasets
├── messages/               # Translation files (en, hi, kn, ml, pa, te)
├── docs/                   # Project documentation & presentation draft
└── public/                 # Static assets, PWA manifest & service worker
```
