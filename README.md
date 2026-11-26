# TogetherList: Family lists, together

A mobile-friendly, static web app for shared groceries, shopping, errands, tasks, movies, and series. Built to host on **GitHub Pages** with **Firebase Authentication + Cloud Firestore** providing private family access and live updates.

## Features in this version

- Create, rename, and delete multiple lists; five suggested starter lists (groceries, home shopping, personal shopping, movies and series, family tasks).
- Add items quickly or open the full form to enter quantity, units, store, due date/time, priority, assignee, notes, and watchlist details (movie/series, platform, season/episode, optional link).
- Check off purchased/completed items. They instantly leave the active list. Use **Show completed** to see or restore them. An immediate **Undo** is also offered.
- Search and filter items by priority, upcoming dates, and overdue status. Overview shows summaries and the nearest deadlines.
- Multiple family members share the same data using Google sign-in and Cloud Firestore's live listeners.
- An extra refresh occurs at **9:00 AM and 9:00 PM in the viewer's local time** when the page is running. Opening or returning to the app gets current data. Browsers cannot run a static page's JavaScript at 9 or 21 when the page is fully closed.
- Demo mode automatically works without any cloud setup. **Demo is saved only to that browser/device**, with an obvious demo indicator. Cross-tab changes are picked up locally.
- Responsive layout, add-to-home-screen manifest, export-to-JSON backup.

## Part A: Try it before configuring Firebase

**Easy option:** If you received `TogetherList_Interactive_Preview.html` with this ZIP, just double-click it. This standalone preview needs no server. It is local demo mode only, not connected to your family. The HTML preview is a separate convenience file and does not need to be uploaded to GitHub.


Serve the unzipped folder from a local development server, e.g. `python -m http.server 8000`, then open `http://localhost:8000/`. You can also upload the files to a GitHub Pages repository to preview them. Until the Firebase configuration is completed, the app runs in **local demo mode**, and other people will NOT see your changes.

## Part B: Set up your private Firebase data store

These instructions must be done once by the family organiser.

1. Visit https://console.firebase.google.com/ and create a Firebase project for your family.
2. In **Build > Authentication > Sign-in method**, enable **Google** as a sign-in provider. Follow Firebase's instructions if it requests a project support email.
3. In **Build > Firestore Database**, create a Cloud Firestore database. Choose a location close to most family members. **Do not leave the database in unrestricted/test-mode rules**: set the secure rules in step 5 before adding real information.
4. Under **Project settings > General > Your apps**, create a **Web app** and copy its `firebaseConfig` values. Edit `firebase-config.js` and replace `apiKey`, `authDomain`, `projectId`, and `appId` with your real web app values. Some projects provide extra fields, which can be included if required. The Firebase web API key is a public client identifier, **not a private admin key**. Never include a service-account JSON file, private key, or credentials in this repository.
5. Open **Firestore Database > Rules**. Copy everything from `firestore.rules` and replace the **example emails** (`your-email@gmail.com`, `family-member@gmail.com`) with the exact Google addresses you and your family will use. Publish the rules in **Firebase Console**. **Do not commit your real family email addresses to a public GitHub repository**; leave the placeholder examples in the committed `.rules` file. Using an allowlist plus an `email_verified` check means only those approved Google sign-ins may access `/lists` and `/items`.
6. **Authentication > Settings > Authorized domains**: add the hostname that serves your app, e.g. `YOUR-GITHUB-USERNAME.github.io` (without `https://` or the repository path). If you use a custom domain later, add it too. A site on localhost may also need `localhost` listed for local tests.
7. Reload the hosted app, sign in with one of the allowlisted Google accounts, then select **Create starter lists** or create custom lists. Other approved family members sign in to the same link and see the same lists.

**Important**: A publicly accessible GitHub Pages site is not itself private. The backend is private because of its Firebase Authentication and *published Firestore security rules*. Do not put sensitive secrets, patient/medical information, passwords, or private documents into lists. Family members on the allowlist can currently see, edit, and delete all family lists.

## Part C: Publish the app on GitHub Pages

1. Create a repository, for example `togetherlist`. A public repository is easiest for free GitHub Pages hosting; avoid putting personal/private information into code.
2. Upload the **contents** of this folder at the **root** of the repository (`index.html`, `app.js`, `styles.css`, `firebase-config.js`, `icon.svg`, `manifest.webmanifest`, `.nojekyll`, `firestore.rules`, `README.md`). Do not upload the ZIP as the only file.
3. On GitHub, open **Settings > Pages > Build and deployment**. Choose **Deploy from a branch**, branch `main`, folder `/(root)`, then **Save**.
4. Your link should appear in Pages once deployment succeeds. It will usually look like `https://YOUR-USERNAME.github.io/togetherlist/`.
5. Add `YOUR-USERNAME.github.io` as an authorised Firebase Authentication domain (Part B), and share the link only with approved family members.
6. On phones, open the link in a browser. The website is responsive and browsers may offer **Add to Home Screen** for convenient access.

## How synchronisation works

- **Real time:** Firebase Firestore `onSnapshot()` listens for changes to lists and items, and pushes them to every open, connected client.
- **Additional checks at 9 AM and 9 PM:** the page calls server fetches in each device's local timezone while that page remains active. Background tabs can delay timers; a resumed tab checks again.
- **When closed:** nothing is running on the phone, but Firestore retains the changes. Opening the site again fetches them. No server-side scheduled process is needed.
- **Demo mode:** no family sync. `localStorage` only. Moving the files to GitHub does not make demo data shared.
- **Offline:** the app does not promise persistent offline edits. Use it with internet access for reliable sharing.

## Editing family membership

To add a new person, copy their **Google account email** into the allowlist in **Firebase Console > Firestore Database > Rules**, then **Publish** again. To remove someone, remove their email and publish; access ends when rules are enforced. Revoke individual access when appropriate. The browser's local cache could still contain already viewed content, so do not treat this as a guarantee of secure deletion from a family member's device.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App structure and forms |
| `styles.css` | Mobile-first visual design |
| `app.js` | Interactions, demo store, Firebase live sync |
| `firebase-config.js` | Your public Firebase web app settings |
| `firestore.rules` | Example secure family allowlist rules, copy into Firebase Console |
| `manifest.webmanifest`, `icon.svg` | Home-screen appearance |
| `.nojekyll` | GitHub Pages static asset handling |

## Current scope and potential future additions

The app supports one shared family space, not separate independent households. Each signed-in family member has equal permission to change shared data. Version 2 does **not** include push notifications, automated reminders when the site is closed, image attachments, barcode scanning, product pricing, recurring task generation, managed invitations inside the app, or offline conflict resolution. Those could be added in a later build with additional Firebase features.

## Technical notes

- Pure HTML/CSS/JavaScript with modular Firebase Web SDK v11.10.0 from Google's CDN.
- Firestore collections: `/lists/{listId}`, `/items/{itemId}`. All family data belongs to one Firebase project.
- Date and time are entered as local calendar values. Families across different timezones should agree which local time a deadline refers to; this version does not enforce a shared household timezone.
- If Google sign-in reports `auth/unauthorized-domain`, check Firebase Authentication authorised domains. If Firestore reports `permission-denied`, confirm the account's email matches the allowlist and the rules were published.
- No hosting or cloud project was created automatically. You control Firebase settings, the allowed emails, hosting, and billing. Firebase may have free usage quotas and charges depending on the plan, usage and current service terms.

## V2 dashboard and football
Saturday and Sunday show shopping first; weekdays show dated priorities. My tasks matches the signed-in Google email (preferred) or exact display name in Assigned to. In demo mode use Change demo name. This is a personal filter, not private storage: approved family members can still see all assignments. Existing families can create a Family tasks list manually. Football uses the unofficial ESPN public scoreboard endpoint for Scottish Premiership, Premier League and Champions League, checks on opening (six-hour cache), on manual refresh and at the scheduled checks while open. Browser/network restrictions or upstream changes may prevent loading. No paid sports API or secret key is used. Cached fixtures are marked if a request fails. No fixture data is written into Firestore.
