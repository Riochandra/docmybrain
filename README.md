# Journal: static site on Vercel + Firestore (Google sign-in)

1. Firebase console: create a Firestore database (asia-southeast1).
2. Authentication -> Sign-in method -> enable Google.
3. Authentication -> Settings -> Authorized domains -> add your Vercel domain (e.g. my-journal.vercel.app).
4. Project settings -> Your apps -> add a Web app -> copy the config into `firebaseConfig`
   near the bottom of `public/index.html`.
5. Firestore -> Rules: paste `firestore.rules`, replace YOUR_GMAIL@gmail.com with your Google account, publish.
6. Deploy to Vercel (no build settings, no env vars; it just serves `public/`).
7. Open the site, sign in, then the arrows menu -> Import journal... -> backup JSON -> Replace all.
