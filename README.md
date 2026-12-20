# Flutter & Dart Projects Showcase — M Sohail Abbas Kalyar

I am a Computer Science Teacher & Lab In-Charge, a Flutter/Dart developer, and an MS IT student researching quantum-safe cybersecurity at the University of Sargodha.

This repository is my **project roadmap**: apps designed for real users in Pakistan — schools, small businesses and students. I will build them step by step with vibe coding (AI-assisted development) combined with manual testing of every flow.

> **Honest status note:** Five projects below now have code available in their own linked repositories (unpublished portfolio projects, not completed products); the remaining projects are planned ideas. Each project is labelled Planned / Code available, and the label only changes when real code exists in its own repository with a README.

## Latest Flutter technology notes (learning targets)

Technologies I am learning and plan to use across these projects — listed as learning targets, not claimed mastery:

- **UI:** Material 3 design, Impeller rendering engine
- **State management:** Riverpod and Bloc
- **Navigation:** GoRouter (declarative routing, deep links)
- **Local storage:** Drift (type-safe SQLite) for offline-first data
- **Networking:** REST APIs with Dio (interceptors, error handling)
- **Backend options:** Supabase and Firebase (auth, database, storage)
- **Code push:** Shorebird for over-the-air Dart updates
- **Testing:** flutter_test (unit/widget) and Patrol (integration testing), plus my manual SQA testing
- **Tooling:** Melos (monorepos), FVM (Flutter version management), Very Good CLI (project scaffolding)
- **Multi-platform:** Flutter Web and Desktop from one codebase
- **AI features:** Gemini API and ML Kit (for example OCR/text recognition where useful)
- **Quality:** Accessibility support and Urdu/English localisation for Pakistani users

## Flagship projects (12)

### 1. [School Lab Manager](https://github.com/DevSohail26/school-lab-manager) — Status: Code available
- **Problem:** School computer labs track inventory, issued items and faults on paper registers.
- **Key features:** Lab inventory, issue/return records, fault reporting, lab timetable.
- **Tech to use/learn:** Material 3, Riverpod, Drift (offline-first), GoRouter.
- **Difficulty:** Medium
- **Why it impresses:** A real daily problem from my own lab in-charge role; shows offline-first design customers actually need.

### 2. [Smart Attendance QR](https://github.com/DevSohail26/smart-attendance-qr) — Status: Code available
- **Problem:** Manual attendance wastes class time and reports are hard to compile.
- **Key features:** QR-code attendance, offline sync when internet returns, attendance reports for teachers.
- **Tech to use/learn:** Camera/QR scanning, Drift, Supabase or Firebase sync, charts.
- **Difficulty:** Medium–Hard
- **Why it impresses:** Offline sync is a developer-level skill; schools are a clear customer.

### 3. [Small Shop Order Manager](https://github.com/DevSohail26/small-shop-order-manager) — Status: Code available
- **Problem:** Small shops in Pakistan take orders on WhatsApp and lose track of stock and payments.
- **Key features:** WhatsApp order entry, stock tracking, simple billing and dues record.
- **Tech to use/learn:** Material 3, Bloc, Drift, Urdu/English localisation.
- **Difficulty:** Medium
- **Why it impresses:** Built for a huge local market; shows business understanding, not just code.

### 4. Clinic Appointment App — Status: Planned
- **Problem:** Small clinics manage appointments by phone and paper diary.
- **Key features:** Doctor time slots, appointment reminders, basic patient records.
- **Tech to use/learn:** GoRouter, REST APIs with Dio, local notifications.
- **Difficulty:** Medium–Hard
- **Why it impresses:** Healthcare scheduling shows careful data handling and reminder logic.

### 5. Restaurant POS Lite — Status: Planned
- **Problem:** Small restaurants need affordable billing without expensive POS systems.
- **Key features:** Menu management, table orders, billing, kitchen order view.
- **Tech to use/learn:** Riverpod, Drift, Flutter Desktop/Tablet layouts.
- **Difficulty:** Hard
- **Why it impresses:** Multi-screen, multi-role workflow from one codebase (mobile + desktop).

### 6. Study Planner for Students — Status: Planned
- **Problem:** Students struggle to track syllabus coverage before exams.
- **Key features:** Syllabus tracker, study reminders, progress charts.
- **Tech to use/learn:** Material 3, charts, local notifications, Drift.
- **Difficulty:** Easy–Medium
- **Why it impresses:** Directly useful to my own students; clean charts and reminders.

### 7. [Job Application Tracker](https://github.com/DevSohail26/job-application-tracker) — Status: Code available
- **Problem:** Job seekers lose track of applications, deadlines and interview preparation.
- **Key features:** Application list with status, deadline reminders, interview prep notes.
- **Tech to use/learn:** Riverpod, GoRouter, Drift, Material 3.
- **Difficulty:** Easy–Medium
- **Why it impresses:** A polished CRUD app with filters — a perfect first portfolio piece.

### 8. [Expense & Bill Tracker](https://github.com/DevSohail26/expense-bill-tracker) — Status: Code available
- **Problem:** Households juggle electricity/gas bills and monthly budgets without a clear record.
- **Key features:** Bill due-date reminders, expense categories, budget charts, Urdu/English interface.
- **Tech to use/learn:** Charts, localisation (Urdu/English), Drift, notifications.
- **Difficulty:** Medium
- **Why it impresses:** Localisation + charts shows product thinking for Pakistani users.

### 9. Cyber Safety Learning App — Status: Planned
- **Problem:** Students and families fall for phishing and weak passwords.
- **Key features:** Phishing-awareness lessons, password-strength checker, safety quizzes (education only).
- **Tech to use/learn:** Material 3, quiz engine, accessibility.
- **Difficulty:** Easy–Medium
- **Why it impresses:** Connects my teaching and cybersecurity studies in one useful app.

### 10. PQC TLS Explorer — Status: Planned
- **Problem:** Post-quantum cryptography in TLS is hard to visualise for students and researchers.
- **Key features:** Educational visualiser of the TLS handshake and where post-quantum algorithms fit (research demo — no fake results claimed).
- **Tech to use/learn:** Custom animations, Flutter Web, step-by-step diagrams.
- **Difficulty:** Hard
- **Why it impresses:** A unique research-linked demo almost no portfolio has; ties directly to my MS IT work.

### 11. Property & Rent Finder Sargodha — Status: Planned
- **Problem:** Finding rental property in Sargodha relies on scattered social-media posts.
- **Key features:** Property listings, filters (area, rent, rooms), map view, contact owner.
- **Tech to use/learn:** REST APIs with Dio, maps, image handling, Supabase/Firebase backend.
- **Difficulty:** Hard
- **Why it impresses:** A local marketplace shows API, maps and search/filter skills.

### 12. Agriculture Mandi Price App — Status: Planned
- **Problem:** Farmers need current crop/mandi prices and weather before selling.
- **Key features:** Crop price list, weather information, farmer notes.
- **Tech to use/learn:** REST APIs with Dio, offline caching with Drift, Urdu interface.
- **Difficulty:** Medium–Hard
- **Why it impresses:** Serves Punjab farmers — real social impact plus API skills.

## My vibe-coding workflow

1. Write the feature list and screens on paper first.
2. Generate/build one screen at a time with AI assistance.
3. Run the app and manually test every flow (my SQA practice).
4. Fix errors, simplify code I do not understand, and learn the concept.
5. Commit small, frequent changes with clear messages.
6. Finish each project with a README, screenshots and a short demo description.

## Roadmap order

1. School Lab Manager
2. Job Application Tracker
3. Expense & Bill Tracker
4. Smart Attendance QR
5. Small Shop Order Manager

Then the remaining projects above, in order of learning value.

## Contact

- Email: muhammad.sohail.abbas.kalyar@gmail.com
- LinkedIn: https://www.linkedin.com/in/msohailabbaskalyar/
- Location: Sargodha, Punjab, Pakistan
## Related repositories

- [Computer Science Teacher Repository](https://github.com/DevSohail26/computer-science-teacher-repository) — school ICT/CS policies, curriculum maps, lesson templates and open-access student books
- [Computer Science Teaching Resources](https://github.com/DevSohail26/computer-science-teaching-resources)
- Medium: https://medium.com/@msohailabbaskalyar
