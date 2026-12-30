# Nexflow

Nexflow is a focused, responsive task board for planning and tracking work.
It includes a three-column workflow, drag-and-drop task movement, priorities,
labels, descriptions, progress tracking, timeline metadata, and light/dark themes.

The app is a framework-free single-page application. When Firebase is configured,
tasks sync in real time between signed-in devices. Otherwise, it falls back to a
browser-local board.

## Features

- New, In Progress, and Completed task columns
- Drag-and-drop task status changes
- Task descriptions, labels, and low/medium/high priorities
- Task counts and overall completion progress
- Created, started, and completed timestamps
- Email/password authentication
- Real-time Firestore synchronization
- Local-storage fallback for offline/demo use
- Responsive layout and light/dark theme support
- Animated, interactive dashboard header

## Project structure

```text
nexflow/
├── index.html        App markup, styles, and JavaScript
├── firestore.rules   Firestore access rules
├── vercel.json       Static deployment headers and URL settings
├── LICENSE           MIT license
└── README.md
```

## Run locally

The app uses ES modules from Google's Firebase SDK CDN, so serve it through an
HTTP server rather than opening `index.html` directly.

```bash
# From the project directory
python -m http.server 8080
```

Then open `http://localhost:8080`.

With Node.js instead:

```bash
npx serve .
```

Without a configured Firebase project, Nexflow opens with its browser-local
board. Tasks are stored in `localStorage` and remain on the current browser.

## Configure Firebase

1. Create a project in the [Firebase Console](https://console.firebase.google.com).
2. Add a Web app to the project.
3. Enable **Email/Password** under **Authentication → Sign-in method**.
4. Create a Firestore database.
5. Copy the Web app's Firebase configuration.
6. Replace the `firebaseConfig` object near the bottom of [`index.html`](./index.html)
   with your project values.
7. Publish [`firestore.rules`](./firestore.rules) from the Firestore **Rules** tab.

The included rules restrict each signed-in user to their own tasks:

```text
users/{uid}/tasks/{taskId}
```

You may also need to add your local or deployed URL under **Authentication →
Settings → Authorized domains**.

### Firebase Web configuration

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.firebasestorage.app",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

Firebase Web configuration identifies the project; it is not an authentication
secret. Access remains protected by Firebase Authentication and the Firestore
rules.

## Deploy to Vercel

This is a static site with no build step.

1. Push the project to GitHub.
2. Import the repository in [Vercel](https://vercel.com).
3. Select **Other** as the framework preset.
4. Leave the build command empty.
5. Set the output directory to `./`.
6. Deploy.

The existing [`vercel.json`](./vercel.json) adds common security headers and
disables trailing slashes for clean URLs.

After deployment, add the Vercel domain to Firebase Authentication's authorized
domains.

## Development notes

- The app is contained in `index.html`; it has no package or build dependencies.
- Firebase SDK modules are loaded from `https://www.gstatic.com/firebasejs/10.12.2`.
- Online task data is stored under `users/{uid}/tasks/{taskId}`.
- Local demo data is stored under the `nexflow-offline-cache` key.
- Theme preference and the remembered email are stored in `localStorage`.

## License

Released under the [MIT License](./LICENSE).
