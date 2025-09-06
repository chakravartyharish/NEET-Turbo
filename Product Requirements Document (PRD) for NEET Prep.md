<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Product Requirements Document (PRD) for NEET Prep AI Platform

## Document Overview

**Document Version**: 1.0
**Date**: September 5, 2025
**Author**: Perplexity AI Assistant (based on conversation history)
**Purpose**: This PRD provides a comprehensive, step-by-step blueprint for building a scalable, AI-powered NEET preparation platform. It incorporates all features discussed in our conversation, including core learning tools, social elements, gamification, admin consoles, and advanced AI/AR capabilities. The platform is built using Next.js 14 (App Router), Vercel for deployment, and Supabase for database/auth/storage.

The development is structured in phases to ensure iterative progress, with detailed technical specifications, user flows, and implementation guidelines. This PRD assumes a team of 4-6 (1 PM, 2-3 developers, 1 designer, 1 AI specialist). Total estimated timeline: 6-9 months for MVP to full launch.

**Key Assumptions**:

- Budget for third-party services (OpenAI, Upstash Redis, Stripe).
- Access to NEET question data (30 years' worth).
- Compliance with data privacy laws (e.g., DPDP Act in India).
- Team familiarity with React/Next.js and PostgreSQL.

**Success Metrics**:

- User Acquisition: 10K MAU in first 6 months.
- Engagement: 70% daily retention, average 45 min/session.
- Conversion: 15% free-to-premium rate.
- Satisfaction: NPS > 8/10.

**Risks**:

- AI costs exceeding budget (mitigate with rate limiting).
- Data privacy breaches (mitigate with RLS and audits).
- Scalability issues (mitigate with partitioning and edge functions).

***

## 1. Product Vision and Objectives

### Vision

Build an innovative, AI-driven platform that transforms NEET preparation from rote learning to an engaging, personalized, and collaborative experience. It combines 30 years of historical questions with cutting-edge AI, AR, social features, and analytics to help students achieve top scores while fostering community and mental well-being.

### Objectives

- **Educational Impact**: Improve student performance by 20-30% through adaptive learning and real-time feedback.
- **User Growth**: Achieve viral growth via referrals and social features.
- **Monetization**: Generate revenue through freemium model (₹249/mo premium) and B2B partnerships.
- **Innovation**: Lead EdTech with multimodal AI (voice, AR, VR) and social integration.
- **Scalability**: Support 1M+ users with 99.9% uptime.


### Target Audience

- **Primary**: 16-19 year-old NEET aspirants (India, 2M+ annual takers).
- **Secondary**: Coaches/institutes (B2B), parents (monitoring tools).
- **Personas**:
    - **Aspirant Amit**: 17, rural student, needs affordable, offline-capable tools.
    - **Coach Priya**: 35, institute owner, requires analytics for 100+ students.
    - **Parent Raj**: 45, wants progress tracking without technical hassle.

***

## 2. Features and Requirements

Features are grouped by category. Each includes description, user stories, technical specs, and dependencies.

### 2.1 Core Learning Features

#### Feature 1: 30-Year NEET Question Bank

- **Description**: Digitized, searchable database of questions with solutions.
- **User Stories**:
    - As a student, I can search questions by year/subject/topic.
    - As a coach, I can assign questions to groups.
- **Technical Specs**:
    - Database: Supabase table `neet_questions` (partitioned by year).
    - API: GET /api/quiz/questions?year=2020\&subject=Physics (with pagination, filters).
    - Frontend: React component with infinite scrolling, search bar (using TanStack Query).
    - Offline: Cache via IndexedDB (idb-keyval).
- **Dependencies**: OCR script for ingestion (Tesseract.js).


#### Feature 2: Interactive Quiz System

- **Description**: MCQ quizzes with instant scoring and explanations.
- **User Stories**:
    - As a student, I take timed quizzes and see results.
    - As a premium user, I get adaptive difficulty.
- **Technical Specs**:
    - Database: `quiz_attempts` table (partitioned by month).
    - API: POST /api/quiz/submit (validate answers, calculate score).
    - Frontend: Dynamic form with radio buttons, timer (useState + useEffect).
    - Adaptive Logic: Use IRT (item response theory) to select questions based on ability score.
- **Dependencies**: AI explanation integration.


#### Feature 3: AI-Powered Explanations

- **Description**: On-demand AI breakdowns of answers.
- **User Stories**:
    - As a student, I click "Ask AI" after a wrong answer.
- **Technical Specs**:
    - API: POST /api/ai/explain (OpenAI GPT-4o-mini, rate-limited).
    - Frontend: Modal with streaming response (useSWR for polling).
    - Rate Limiting: Redis (Upstash) for per-user limits (100/hour premium).
- **Dependencies**: Fine-tuning pipeline for custom model.


#### Feature 4: Voice AI Tutor ("NEET Buddy")

- **Description**: Conversational voice chat for doubts.
- **User Stories**:
    - As a student, I speak a question and get spoken response.
- **Technical Specs**:
    - Frontend: Web Speech API for recognition, SpeechSynthesis for TTS.
    - API: POST /api/ai/voice (Whisper for transcription, GPT for response).
    - Realtime: Supabase channel for streaming.
- **Dependencies**: WebRTC for advanced audio.


#### Feature 5: Scan \& Battle AR

- **Description**: Scan printed questions for AR battles.
- **User Stories**:
    - As a student, I scan a question and "battle" AI.
- **Technical Specs**:
    - Frontend: expo-camera (native) or getUserMedia (web) + Tesseract.js for OCR.
    - API: POST /api/ai/battle (GPT for step-by-step battle logic).
    - AR: model-viewer for 3D (web), ARKit/ARCore (native).
- **Dependencies**: Image preprocessing (sharp.js).


#### Feature 6: Personalized Study Plans

- **Description**: AI-generated schedules based on performance.
- **User Stories**:
    - As a student, I get a weekly plan with weak area focus.
- **Technical Specs**:
    - API: POST /api/ai/study-plan (GPT with JSON response format).
    - Frontend: Calendar view (react-big-calendar).
- **Dependencies**: Progress tracking data.


#### Feature 7: Performance Analytics Dashboard

- **Description**: Visual insights into progress.
- **User Stories**:
    - As a student, I see charts of my accuracy trends.
- **Technical Specs**:
    - Database: Materialized view `student_performance_summary`.
    - API: GET /api/analytics/progress (aggregated queries).
    - Frontend: Recharts for line/bar charts.
- **Dependencies**: Cron jobs for summaries.


#### Feature 8: Mock Test Engine

- **Description**: Full-length timed tests.
- **User Stories**:
    - As a student, I simulate NEET with proctoring.
- **Technical Specs**:
    - API: GET /api/quiz/mock (random question selection).
    - Frontend: Timer, full-screen mode, webcam proctoring (face-api.js).
- **Dependencies**: Adaptive IRT logic.


### 2.2 Authentication \& User Management

- **Description**: Secure user accounts with roles.
- **User Stories**:
    - As a user, I sign up/login with email/password.
- **Technical Specs**:
    - Supabase Auth with RLS.
    - Middleware for route protection.
    - Server Actions for signUp/signIn/signOut.
- **Dependencies**: Stripe for subscriptions.


### 2.3 Monetization \& Growth

- **Description**: Freemium model with referrals.
- **User Stories**:
    - As a user, I earn credits by referring friends.
- **Technical Specs**:
    - Database: `referrals` and `ai_credits` tables.
    - API: POST /api/referrals/create, integration with signup.
    - Frontend: Dashboard section for code/credits.
- **Dependencies**: Rate limiter for AI usage.


### 2.4 Community \& Social Features

- **Description**: Chat, groups, calls.
- **User Stories**:
    - As a student, I join groups and video call.
- **Technical Specs**:
    - Database: `study_groups`, `messages` (realtime).
    - WebRTC for calls, Supabase channels for signaling.
    - Frontend: Collaborative whiteboard with canvas.
- **Dependencies**: Realtime subscriptions.


### 2.5 Administrative \& B2B Features

- **Description**: Coach dashboard.
- **User Stories**:
    - As a coach, I monitor student progress.
- **Technical Specs**:
    - Dedicated routes with RLS for coaches.
    - API: GET /api/admin/analytics.
    - Frontend: Data tables (TanStack Table).
- **Dependencies**: Role-based auth.


### 2.6 Technical \& Platform Features

- **Description**: Mobile, offline, multilingual.
- **User Stories**:
    - As a user, I use the app offline.
- **Technical Specs**:
    - PWA with next-pwa, IndexedDB for caching.
    - Capacitor for native wrapper.
    - next-intl for localization.
- **Dependencies**: Service workers.


### 2.7 Analytics \& Optimization

- **Description**: A/B testing, monitoring.
- **User Stories**:
    - As an admin, I run A/B tests.
- **Technical Specs**:
    - Vercel Analytics integration.
    - Middleware for variant assignment.
    - Sentry for error tracking.
- **Dependencies**: Redis for flags.

***

## 3. Technical Architecture

- **Frontend**: Next.js 14 App Router, Tailwind CSS, React Query, Zustand.
- **Backend**: Vercel Edge/Serverless Functions, Supabase (Postgres, Realtime, Storage).
- **AI**: OpenAI API with fine-tuning, Tesseract for OCR.
- **Realtime**: Supabase Channels, WebRTC.
- **Deployment**: Vercel (auto-scaling), GitHub Actions CI/CD.
- **Monitoring**: Vercel Analytics, Sentry, Upstash for caching.

***

## 4. User Flows

- **Onboarding**: Sign up → Referral code → Quiz tutorial → Dashboard.
- **Quiz Flow**: Select year/subject → Answer questions → Submit → AI explanation.
- **Voice Tutor**: Press mic → Speak → Streaming response → Feedback.
- **Social Flow**: Join group → Chat → Start video call → Collaborate on whiteboard.

***

## 5. Non-Functional Requirements

- **Performance**: <2s page load, <1s API response.
- **Scalability**: Handle 1M users (partitioning, edge functions).
- **Security**: RLS, HTTPS, OWASP compliance.
- **Accessibility**: WCAG 2.1 AA, multilingual.
- **Offline**: PWA with caching.

***

## 6. Development Roadmap (Step-by-Step Phases)

### Phase 1: Foundation (Weeks 1-4)

- Set up Next.js project, Supabase integration.
- Implement auth and question bank.
- Build basic quiz UI.


### Phase 2: Core Learning (Weeks 5-8)

- Add AI explanations, voice tutor.
- Implement scan \& battle AR.


### Phase 3: Social \& Community (Weeks 9-12)

- Build groups, chat, video calls, whiteboard.


### Phase 4: Analytics \& Monetization (Weeks 13-16)

- Dashboards, study plans, subscriptions, referrals.


### Phase 5: Admin \& Optimization (Weeks 17-20)

- Coaching console, A/B testing, performance tweaks.


### Phase 6: Mobile \& Launch (Weeks 21-24)

- PWA/native wrapper, multilingual, testing, deploy.


### Phase 7: Post-Launch Iteration (Ongoing)

- Fine-tuning, new features (VR, gamification).

***

## 7. Testing \& Launch Plan

- Unit: Jest for components/APIs.
- E2E: Cypress for flows.
- Beta: 100 users, iterate on feedback.
- Launch: Soft rollout, monitor metrics.

This PRD is self-contained for building the app. Adjust based on resources.

