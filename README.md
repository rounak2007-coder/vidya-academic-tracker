# Vidya - cloud version (100% free setup)

Real Google + email login, and your data syncs between phone and laptop.
Uses only Firebase's **free Spark plan** - no card needed.

> Phone-number SMS login is NOT included: Firebase charges per SMS and requires
> a billing account for it. Google login + email/password are free and work everywhere.

## Setup (about 15 minutes)

1. Go to https://console.firebase.google.com -> **Add project** (turn Google Analytics off). Stay on the free **Spark** plan.
2. In the project, click the **</>** (Web) icon -> register an app (any name) -> copy the `firebaseConfig` values into **firebase-config.js**.
3. **Build -> Authentication -> Get started -> Sign-in method**: enable **Google** and **Email/Password**. (Do not enable Phone.)
4. **Build -> Firestore Database -> Create database** (production mode, pick a region near you, e.g. Mumbai `asia-south1`). Then open the **Rules** tab, paste the contents of **firestore.rules**, and click **Publish**.
5. **Authentication -> Settings -> Authorized domains**: add the domain where you host the site (`localhost` and the `*.firebaseapp.com` / `*.web.app` domains are already allowed). Without this, Google login says "unauthorised domain".

## Put it online (free)

**Option A - Firebase Hosting**
```
npm install -g firebase-tools
firebase login
firebase use --add        # choose your project
firebase deploy --only hosting
```
Your site: `https://YOUR_PROJECT.web.app`

**Option B - Netlify Drop (no commands):** drag this whole folder onto https://app.netlify.com/drop, then add the Netlify address to Authorized domains (step 5).

**Test on your computer first:** run `python3 -m http.server 8000` inside this folder and open http://localhost:8000 (double-clicking the file will not work).

## Good to know
- Each student's data is one private document (`users/<uid>`); the rules stop everyone else from reading it.
- On first login, the app offers to import data saved earlier in that browser.
- Free limits (Firestore: 20K writes/day, 50K reads/day, 1 GiB) comfortably cover a few hundred students.
- Changes are saved about a second after you tick or add something. The header shows "synced" / "not synced".
