NEW CHENNAI COLLECTION WEBSITE

Files:
- index.html: customer product catalogue and WhatsApp order link
- admin.html: Firebase email/password admin login; add, edit and delete products
- config.js: Firebase web app configuration

BEFORE UPLOADING:
1. Open config.js in Notepad.
2. Replace PASTE_YOUR_FIREBASE_API_KEY_HERE with the apiKey value from Firebase Project settings > General > Your apps > SDK setup and configuration > Config.
3. Save the file.
4. Do not put passwords, service-account JSON, or private keys in these files.

GITHUB PAGES:
1. Upload index.html, admin.html, and config.js to the root of the GitHub repository (not inside a subfolder).
2. In GitHub repository Settings > Pages, choose Deploy from a branch, branch main, folder /(root), then Save.
3. Wait for the Pages URL to appear.

FIRESTORE RULES expected for this starter app:
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /products/{productId} {
      allow read: if true;
      allow create, update, delete: if request.auth != null && request.auth.token.email == "YOUR_ADMIN_EMAIL";
    }
  }
}

IMPORTANT:
- Replace YOUR_ADMIN_EMAIL in Firestore Rules with the email used for the Firebase admin account, then Publish.
- Product photos are resized and stored as base64 in Firestore documents. This is intended only for a small starter catalogue; Firestore document size limits apply. For a larger catalogue, migrate photos to Firebase Storage and check its current billing/plan requirements.
- Firebase apiKey is a client configuration value, not an admin password. Keep Firestore rules restrictive.
