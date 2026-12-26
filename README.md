# Balu Live Location

Consent-based live location sharing starter for a responsive website and an Android wrapper.

## Important
- This app does **not** locate people from a phone number.
- A person must sign in, press **లైవ్ లొకేషన్ ప్రారంభించు**, and grant device location permission.
- The person sharing can stop at any time.
- A share URL is a private bearer link: anyone who has the exact link can view the active location. Share it only with trusted people.
- This is a starter project, not a production-audited tracking service. Test security rules and privacy requirements before public launch.

## 1. Firebase setup
1. Create a project at https://console.firebase.google.com/
2. Add a Web App and copy its config.
3. Enable **Authentication → Phone**. Add your website domain under Authorized domains. For development, use Firebase test phone numbers to avoid real SMS charges.
4. Create a **Cloud Firestore** database.
5. In Firestore Rules, paste `firestore.rules` and publish.
6. Copy `.env.example` to `.env` and fill in your Firebase values. Do not commit `.env` to a public repository.

## 2. Run the website
Install Node.js LTS, then in this folder:
```bash
npm install
npm run dev
```
Open the local URL shown by Vite. Phone auth requires a configured Firebase project and an authorized domain. Location access generally requires HTTPS (localhost is allowed for development).

## 3. Build website
```bash
npm run build
```
Deploy the `dist` folder to Firebase Hosting, Vercel, Netlify, or another HTTPS host. Add the deployed domain to Firebase Authentication authorized domains.

## 4. Android app
Install Android Studio and the Android SDK. Then:
```bash
npm run android:add
npm run android:sync
npm run android:open
```
In Android Studio, build and test the app on a real Android device. Location permission prompts are controlled by Android/WebView. For a production app, add and test native foreground-location behavior and a persistent notification if you need reliable background sharing; this starter shares while the app/browser is active.

## Current limitations
- This starter updates location while the sharing screen is active; background tracking is not implemented.
- The share link is a bearer link. Add expiry, revocation, rate limits, audit logs, and stronger access controls before launch.
- Google Maps opens coordinates; an embedded map and contact management can be added next.
- Phone OTP may require billing or verification configuration in Firebase depending on region and usage.
