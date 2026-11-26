# AI-Powered Personalised Learning Content and Quiz Generator
### *Self-Evolving Personalised Learning Intelligence System*

A complete, production-grade, 100% offline-first intelligent educational platform with zero paid cloud API dependencies. Powered by a local Python 3.15 intelligence engine (Scikit-learn, Bayesian Knowledge Tracing, Item Response Theory, SuperMemo SM-2, and Knowledge Graph DAGs), an Express Node.js backend with an in-memory & persisted SQLite database, and a modern responsive React Vite Tailwind CSS frontend.

---

## 1. Core Architecture & Learning Cycle

The system operates on an autonomous 9-stage closed-loop cognitive adaptation cycle:
```
ASSESS → ANALYSE → DIAGNOSE → EXPLAIN → PERSONALISE → PRACTICE → REVISE → EVALUATE → IMPROVE
```

1. **ASSESS**: Dynamic multi-format question generation across 8 question archetypes.
2. **ANALYSE**: Bayesian Knowledge Tracing (BKT) and 1-PL Item Response Theory (IRT) calculate latent student ability ($\theta$) and concept mastery.
3. **DIAGNOSE**: Mistake Intelligence Engine classifies errors into 7 archetypes and the Concept Graph traverses prerequisite dependencies to isolate root knowledge gaps.
4. **EXPLAIN**: Transparent, data-driven "WHY" explanations cite exact student performance data.
5. **PERSONALISE**: Dynamic synthesis of study notes, summaries, worked examples, and flashcards in English, Hindi, and Hinglish.
6. **PRACTICE**: Targeted follow-up problem generation addresses the specific identified error archetype.
7. **REVISE**: SuperMemo SM-2 and Ebbinghaus forgetting curve models calculate exact retrievability $R(t) = e^{-t / S}$ and schedule automated reviews.
8. **EVALUATE**: Formative and summative rubrics calculate Hake normalized learning gain $\langle g \rangle = \frac{\text{Post}\% - \text{Pre}\%}{100 - \text{Pre}\%}$.
9. **IMPROVE**: Digital Learning DNA profile dynamically re-calibrates velocity, accuracy, and cognitive dimensions.

---

## 2. Default Roles & Demo Credentials

Preloaded with verified test accounts across all 3 system roles:

| Role | Email | Password | Pre-configured Data |
| :--- | :--- | :--- | :--- |
| **Student** | `student@learn.ai` | `password123` | Active streak, pre-calibrated Learning DNA radar, weak concepts, mistake history, and spaced repetition queue. |
| **Teacher** | `teacher@learn.ai` | `password123` | Cohort telemetry, class-wide bottleneck hotspots, assignment authoring, and grading. |
| **Admin** | `admin@learn.ai` | `admin123` | System diagnostics, question bank management, SQLite backup/restore, research benchmark runner. |

---

## 3. Technology Stack

- **Frontend**: React 18, Vite, Tailwind CSS, Lucide Icons, Recharts, Canvas-Confetti, IndexedDB (`idb`).
- **Backend API**: Node.js, Express.js, JWT Authentication, Bcrypt password hashing, Multer file processing, CORS.
- **Database**: SQLite3 via `sql.js` (WebAssembly SQLite engine supporting instant zero-dependency execution and automatic disk persistence to `server/learning_app.sqlite`).
- **AI/ML Intelligence Engine**: Python 3.15, Scikit-learn, Scipy, Numpy, rule-based NLP, Bayesian Knowledge Tracing, 1-PL IRT Rasch Model, SuperMemo SM-2, Directed Acyclic Graph (DAG) topological traversal.

---

## 4. Complete 29 Pages Implemented

1. **Landing Page** (`/`): High-converting SaaS overview with interactive learning cycle walkthrough.
2. **Login Page** (`/login`): Authentication with one-click quick demo role switcher.
3. **Registration Page** (`/register`): Role onboarding (Student, Teacher, Admin) with level and language selection.
4. **Forgot Password** (`/forgot-password`): Offline self-service password reset.
5. **Student Dashboard** (`/student-dashboard`): Overall progress, streak counter, BKT mastery chart, today's adaptive plan, and explainable recommendations.
6. **Teacher Dashboard** (`/teacher-dashboard`): Cohort performance, weak topic heatmaps, student roster, and assignment tracking.
7. **Admin Dashboard** (`/admin-dashboard`): System diagnostics, memory footprint, question counts, and research benchmark suite.
8. **Learning Content Generator** (`/content-generator`): Multi-lingual (English, Hindi, Hinglish) notes, document upload (PDF/DOCX/TXT), topic extraction, markdown preview, print/PDF.
9. **Quiz Generator** (`/quiz-generator`): Configurable 8 question types, difficulty tiers, negative marking, and cognitive modes (BKT Adaptive, Spaced Memory, Diagnostic).
10. **Quiz Interface** (`/quiz-interface/:sessionId`): Active testing environment with live countdown timer, pagination, and multi-format response capture.
11. **Quiz Results** (`/quiz-results/:sessionId`): Score breakdown, mistake classification tags, root-cause diagnosis, and confetti celebration.
12. **Learning DNA** (`/learning-dna`): 6-pillar cognitive radar chart (Speed, Accuracy, Mastery, Retention, Consistency, Resilience) and behavioral archetype.
13. **Concept Dependency Graph** (`/concept-graph`): Interactive DAG visualization with root knowledge gap prerequisite traverser.
14. **Mistake Intelligence** (`/mistake-intelligence`): 7 mistake archetypes breakdown, root-cause guidance, and one-click remedial practice drills.
15. **Memory Predictor** (`/memory-predictor`): Spaced repetition scheduler, SM-2 0-5 quality rating console, and 30-day Ebbinghaus forgetting curve simulation.
16. **Study Planner** (`/study-planner`): Adaptive daily schedule prioritizing weak concepts and overdue reviews, 7-day forecast, task completion checklist.
17. **Recommendations** (`/recommendations`): Transparent XAI suggestions with quantitative "WHY" empirical justifications.
18. **Learning Analytics** (`/analytics`): Longitudinal mastery tracking, concept health distribution, and attempt-to-correct ratios.
19. **Courses** (`/courses`): Course catalog and creation portal.
20. **Subjects** (`/subjects`): Core knowledge domains (Computer Science, Mathematics, Physics, Chemistry, Biology).
21. **Chapters** (`/chapters`): Modular chapter and topic breakdowns.
22. **Question Bank** (`/question-bank`): Searchable repository with difficulty, type, and subject filters, plus question authoring.
23. **Flashcards** (`/flashcards`): Interactive 3D flip card revision deck.
24. **Notes** (`/notes`): Markdown note taking, top pinning, and bookmarking.
25. **Assignments** (`/assignments`): Homework submission and grading portal with rubric feedback.
26. **Notifications** (`/notifications`): Activity alerts and spaced repetition review due reminders.
27. **Profile** (`/profile`): User identity, target exams, and study target settings.
28. **Settings** (`/settings`): Dark/light mode theme toggle and security password updates.
29. **Offline Learning Centre** (`/offline-centre`): One-click full student dataset backup (JSON export), restore, and offline diagnostics.

---

## 5. Startup & Execution Instructions

### Windows Quick Start:
Run the PowerShell launcher script:
```powershell
.\start.ps1
```
Or use Command Prompt:
```cmd
start.bat
```
Or run directly with Node:
```powershell
node start.js
```

### Manual Individual Service Launch:
**Backend API Server (Port 5000):**
```powershell
cd server
node index.js
```

**Frontend Dev Server (Port 5173):**
```powershell
cd client
pnpm run dev
```

Open your browser at: **`http://localhost:5173`**

### Running the Python Research Benchmark Suite:
```powershell
python engine/cli.py run_evaluation_benchmarks
```
Expected output:
- **Mistake Classification Macro F1**: $\ge 0.78$
- **Hake Normalized Learning Gain**: $\langle g \rangle \ge 0.75$ (High Gain)
- **Local Engine Latency**: $< 50$ ms (Ultra-low latency offline execution)
