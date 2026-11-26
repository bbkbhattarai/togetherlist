# TogetherList V4 beta – upgrade guide

## Before changing anything
Keep your existing Firebase project, GitHub repository and firebase-config.js. Export your current lists from Settings (each person must export their own private data). Save the old Firestore rules and V3 files. The shared /lists and /items and private /privateUsers/{uid}/lists and /items paths are unchanged.

If your existing account is Google-only, BEFORE deploying V4 sign in to V3 in Edge and use Settings > Set / change password to link a password, then verify email/password sign-in works. Enable Email/Password in Firebase Authentication > Sign-in method first. Do not delete your old account or create another account with a different email; private data is linked to its UID. If you already deployed V4, restore V3 temporarily to link the password. Existing password users can use Forgot password.

## One-time administrator bootstrap
1. Firebase Authentication > Sign-in method: enable Email/Password (not Email link). Keep Google enabled during migration; V4 has no Google login button.
2. Firestore Database > Data > Start collection. Collection ID: familyMembers. Document ID: your actual existing authentication email in lowercase (NOT auto-ID). Add fields exactly as follows:
   - email (string): same lowercase email
   - name (string): your preferred name
   - role (string): admin
   - enabled (boolean): true
   - status (string): invited
   Save. The app sets status active and uid after verified sign-in. Do not type the password in Firestore.
3. Before switching rules, add a document in familyMembers for EVERY previously approved member who should retain access. Same fields, role member, enabled boolean true, status invited. Existing Firebase accounts are retained. Use exact lowercased emails as IDs. Do not put this information into GitHub.
4. Firestore > Rules: paste the entire included firestore.rules and Publish. This replaces the hardcoded family allowlist. If you have unrelated custom rules in the project, merge carefully instead of overwriting. Do not use test mode. If validation fails, keep your old rules and stop. Test rules before relying on privacy.
5. GitHub: replace index.html, app.js, styles.css, README.md. Keep your working firebase-config.js. Do not commit actual email lists or admin secrets. Wait for Pages deployment and reload. Existing Firebase authorised domain stays the same.
6. Sign in with your email and password. If asked to verify, click Send verification email, follow link, then return and click I have verified my email / retry access. Settings > Family management should appear for the administrator. If not, check document ID and field types. Do not delete accounts to troubleshoot.

## Inviting members
Settings > Family management > enter name and email, choose Member or Administrator, then Approve & create invitation. Click Copy invitation next to the approved member and paste into WhatsApp, SMS, email or other channel. The link opens the registration form; email is stated in the message rather than embedded in the URL. They choose a password (12+ characters) and verify their email. Existing accounts should sign in or reset their password rather than register again. Invited status becomes Active on verified access. Revoke and Restore control database access; revoking does not delete the authentication account or previously downloaded information. You cannot revoke yourself in the UI or rules. Another administrator can revoke you; appoint only trusted admins. Firebase project owner can repair access via console. Roles are chosen at invitation; changing existing roles requires Firebase console in this beta.

The app does not precheck email approval before creating Firebase Authentication accounts, to avoid exposing the allowlist to anonymous users. An unapproved or unverified account cannot access family documents. Admins can remove unwanted authentication accounts in the console. All approved members can see the member directory, including invitees' names, email addresses and roles. The directory supplies assignment suggestions; previous free-text assignments still work. Members can change their authentication display name; the directory name is the administrator's invitation label.

Optional contact link: add adminContact: "a-public-contact@example.com" to the existing exported firebaseConfig object, with the required comma. This email will be publicly visible in the website source, so only use an address intended for publication. Otherwise the login page simply tells users to contact the administrator.

## Test before family rollout
- Administrator signs in on Safari without Google OAuth; invite a second account. Verify email and activate; verify status changes. Test password reset.
- Create a shared grocery item and calendar event; confirm both accounts see updates. Assign a task using the email suggestion; verify My tasks.
- Create a private list and item; second account and unauthorised accounts must not be able to read them, including direct Firestore requests. Verify unverified accounts cannot read shared data. Test non-admin attempts to write familyMembers, and revoked member access. Test in Firebase emulator or Rules Playground with representative authentication claims.
- Confirm previous shared lists and UID-specific private lists still appear. Recurring grocery items return seven days after purchase when the app next checks; 9am/9pm refresh runs while open and catches up on return. Football feed is unofficial and may fail. Dates and times are local to each device.
- Preview is local only, uses fictional member data and cannot verify real authentication or privacy. Do not share real email addresses in preview.

## Costs and limitations
Firebase Spark and GitHub Pages remain suitable within free quotas. Firestore rule lookups can count toward reads. No paid API, server-side registration hook or automatic invitation mail. Firebase handles email verification and password reset. No background refresh while app is closed. Private lists are inaccessible to other ordinary app accounts, not to Firebase project administrators. This is beta: JavaScript syntax and ZIP integrity checked; live auth, rules and multi-device testing are required.

## V5 upgrade from V4
Keep your deployed firebase-config.js and existing Firestore rules; V5 uses the same collection paths and permissions. Replace index.html, app.js and styles.css together. No new Firebase setup. The versioned asset URLs help avoid stale browser caches. The optional reminderMinutes item field is backward-compatible. The agenda shows Today, Tomorrow and Next 7 days, with a per-device football toggle. Assignments show member names but retain approved email identifiers in storage; existing name assignments resolve when unambiguous. Calendar day selection reveals events below the grid. Reminder offsets are 0, 10, 30, 60 or 1440 minutes, and require date and time. Reminders are in-app only, checked every 15 seconds while running and when returning to the app; browser suspension or closing the app can delay or prevent them. Date/time semantics remain local device time, not a cross-time-zone event conversion. No background push, OS calendar sync or email reminder delivery. Test on your devices and keep a V4 backup. The ESPN unofficial feed is unchanged and may fail.
