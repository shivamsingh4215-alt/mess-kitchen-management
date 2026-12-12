# Firebase & Firestore Setup Reference

## Project Identifiers (`firebase-applet-config.json`)

- **Project ID**: `mess-kitchen-management` (must match `firebase-applet-config.json` and `.firebaserc`)
- **Firestore Database ID**: `(default)` (must match `firebase-applet-config.json` and `firebase.json`)
- **Auth Domain**: `mess-kitchen-management.firebaseapp.com`

---

## Security Rules & Composite Indexes

- **Rules**: `firestore.rules` enforces email verification (`email_verified == true`), multi-tenant workspace membership (`isWorkspaceMember(wsId)`), RBAC role gates, and append-only audit/waste/payment logs.
- **Indexes**: `firestore.indexes.json` defines all required composite indexes:
  - `auditLogs`: `workspaceId ASC, createdAt DESC`
  - `emailInvites`: `email ASC, status ASC`
  - `invoices`: `workspaceId ASC, monthKey ASC` and `workspaceId ASC, studentUid ASC`
  - `students`, `bookings`, `payments`, `feedback`, `complaints`, `leaveRequests`: `workspaceId ASC` + owner UID field

To deploy rules or indexes with Firebase CLI:

```bash
npx firebase-tools login
npx firebase-tools deploy --only firestore:rules,firestore:indexes --project mess-kitchen-management
```

---

## Authorized Domains (Production & Collaborators)

In **Firebase Console -> Authentication -> Settings -> Authorized domains**:
- `localhost` is allowlisted for local development (`http://localhost:3000`).
- Add `mess-kitchen-management.vercel.app` for the production site and add any custom domain or Vercel preview hostname that needs Google sign-in.
- Under **Authentication -> Sign-in method**, enable **Email/Password** and **Google**. Set the Google support email when prompted.
   - Confirm these settings in the same `mess-kitchen-management` Firebase project used by `firebase-applet-config.json`.

---

## Local Emulator Workflow

1. Start Firebase Auth (`:9099`) and Firestore (`:8080`) emulators:
   ```bash
   npx firebase-tools emulators:start --only auth,firestore
   ```
2. Set `VITE_USE_FIREBASE_EMULATORS=true` in `.env`.
3. Start the app with `npm run dev`.
