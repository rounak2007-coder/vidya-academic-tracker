# 🎓 Vidya — Academic, Attendance & Syllabus Tracker

**Vidya** is a full-stack academic productivity web app built for college students to manage the **75% attendance rule**, track **syllabus backlogs**, and organize **assignments, practicals, and exam countdowns** across devices.

🔗 **Live App:** [vidya-academic-tracker.netlify.app](https://netlify.app)

---

## ✨ Why I Built Vidya
Most to-do apps only tell you what you've finished—they don't show the gap between **what a professor has taught in class** and **what you've actually studied yourself**. As a 1st-year B.Tech CSE student, I built Vidya to solve three everyday college headaches in one clean dashboard:
1. **75% Attendance Anxiety:** Instantly calculates how many classes you can safely skip or need to attend.
2. **Class vs. Self-Study Syllabus Gap:** Dual progress bars let you track *"Covered in class"* separately from *"Completed by me"* so exam backlogs are obvious at a glance.
3. **Scattered Deadlines:** Keeps weekly timetables, practical files, assignments, and exam countdowns synced across phone and laptop.

---

## 🚀 Key Features
* **📊 Dual-Progress Syllabus Tracker:** Unit-by-unit tracking with dual checkboxes (*Taught in class* vs. *Completed by me*) and bulk topic import.
* **🎯 75% Attendance & Bunk Calculator:** Real-time subject-wise percentage tracking (`PPS`, `BEE`, `SMT-1`, etc.) with safe-bunk and recovery alerts.
* **📅 Timetable, Assignments & Practicals:** Dedicated tabs with pending/done status tracking and exam countdown timers.
* **🔥 Streaks & Progress Analytics:** Visual donut charts, subject-wise comparison graphs, and attendance streaks.
* **📁 Data Export:** One-click export to **CSV** or a **printable HTML report**.
* **☁️ Private Cloud Sync & Theme Toggle:** Google & Email authentication via Firebase Auth, per-user isolated Cloud Firestore storage, and snappy Dark/Light mode (`🌓`).

---

## 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Backend & Auth:** Firebase Authentication (Google + Email/Password), Cloud Firestore
* **Security:** Custom Firestore Security Rules (`users/{uid}` isolation)
* **Hosting:** Netlify

---

## ⚙️ Local & Firebase Setup (Run Your Own Copy)

1. **Create a Firebase Project:** Go to [https://google.com](https://google.com) and create a project on the free **Spark plan**.
2. **Add Web App:** Click `</>` (Web) → register your app → copy the `firebaseConfig` object into `firebase-config.js`.
3. **Enable Authentication:** Go to **Build → Authentication → Sign-in method** and enable **Google** and **Email/Password**.
4. **Set Up Firestore & Security Rules:** Go to **Build → Firestore Database** → create a database (e.g., `asia-south1`) → paste the contents of `firestore.rules` into the **Rules** tab and click **Publish**.
5. **Authorize Domain:** Under **Authentication → Settings → Authorized domains**, add your deployed domain (e.g., `your-site.netlify.app`).
6. **Run Locally:**
   ```bash
   python3 -m http.server 8000
   ```
   Open `http://localhost:8000` in your browser.

---

## 🔒 Privacy & Limits
* Each student's data is stored in an isolated document (`users/{uid}`) protected by Firestore security rules—no user can read or modify another student's data.
* Runs comfortably within Firebase's free Spark tier (20K writes/day, 50K reads/day, 1 GiB storage).
