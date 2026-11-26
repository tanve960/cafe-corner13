# Café Corner — Firebase setup files

This folder contains the Firebase project configuration and starter security rules for the Café Corner ordering website.

## Included files

- `firebase.json` — Firebase CLI configuration for Hosting and Firestore rules/indexes.
- `firestore.rules` — starter Firestore security rules.
- `firestore.indexes.json` — composite indexes (currently none required).
- `firebase-config.example.js` — browser Firebase configuration template.
- `.firebaserc.example` — example Firebase project alias file.
- `.gitignore` — ignores local Firebase settings and secrets.

## Before you start

You need a Firebase project and the Firebase CLI.

1. Create a project at <https://console.firebase.google.com/>.
2. In **Project settings → General → Your apps**, register a Web app.
3. Copy the web app configuration values into `firebase-config.example.js` and rename it to `firebase-config.js`.
4. In **Authentication → Sign-in method**, enable **Anonymous** sign-in for customer order submissions.
5. Enable **Email/Password** sign-in for staff accounts.
6. Create a **Cloud Firestore** database.
7. Add your staff account, sign in once, and obtain its Firebase Authentication UID from the Users page.
8. Open `firestore.rules` and replace `REPLACE_WITH_STAFF_AUTH_UID` with the staff UID. Add more staff UIDs to the list if needed.
9. Copy `.firebaserc.example` to `.firebaserc` and replace `YOUR_FIREBASE_PROJECT_ID` with your actual project ID.

## Deploy

Install the Firebase CLI if it is not already installed:

```bash
npm install -g firebase-tools
```

Then, from this folder:

```bash
firebase login
firebase use --add
firebase deploy --only firestore:rules,firestore:indexes
```

To deploy Hosting as well, set the Hosting `public` directory in `firebase.json` to the directory containing your website files, then run:

```bash
firebase deploy
```

## Firestore data model

The rules expect orders in the `orders` collection with these fields:

```json
{
  "id": "CC1234567",
  "table": "4",
  "payment": "Cash",
  "items": [
    { "name": "Veg Burger", "price": 79, "qty": 2 }
  ],
  "createdAt": "Firestore Timestamp",
  "date": "YYYY-MM-DD",
  "status": "New"
}
```

`createdAt` must be a Firestore timestamp (not an ISO string) when using these rules.

## Important integration note

These are Firebase setup/configuration files, not a completed Firebase connection for the existing standalone HTML prototype. The current prototype stores orders in that browser's `localStorage`. To make customer phones and the staff dashboard share live orders, the website code must be updated to:

- initialize Firebase using `firebase-config.js`;
- sign customers in anonymously before creating an order;
- write new orders to `orders` using a Firestore server timestamp;
- sign staff in with Email/Password;
- read the `orders` collection in the staff dashboard using a Firestore realtime listener;
- update order status and delete orders through Firestore.

Do not publish your Firebase Admin SDK private key or service-account JSON in the website. The web app config is not a password, but Firestore Security Rules are essential. Test the rules in the Firebase Emulator before going live.
