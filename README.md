# Ramanand Sewa Trust - React App (CRA)

This is a Create React App project containing the full app UI and Firebase integration (placeholder/dummy config).

## Setup (local)

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start dev server:
   ```bash
   npm start
   ```

3. Build for production:
   ```bash
   npm run build
   ```

## Environment variables

Replace the dummy values in `.env` (or set them in Vercel dashboard) with your Firebase project credentials:

- REACT_APP_FIREBASE_API_KEY
- REACT_APP_FIREBASE_AUTH_DOMAIN
- REACT_APP_FIREBASE_PROJECT_ID
- REACT_APP_FIREBASE_STORAGE_BUCKET
- REACT_APP_FIREBASE_MESSAGING_SENDER_ID
- REACT_APP_FIREBASE_APP_ID
- REACT_APP_INITIAL_AUTH_TOKEN (optional)
- REACT_APP_APP_ID (used as your `appId` for Firestore path)
- REACT_APP_DONATION_LINK

## Deploy to Vercel

1. Create a project on Vercel and connect the repo or upload the folder.
2. In Vercel dashboard -> Settings -> Environment Variables, add the same env vars with real values.
3. Deploy. Vercel will run `npm run build`.

If you want, I can update the project to use **Firebase Storage** for images (instead of storing base64 in Firestore) — that will make the DB smaller and faster. Ask me and I'll update the ZIP.
