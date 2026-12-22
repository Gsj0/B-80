<img width="590" height="1280" alt="The B-80 door app dashboard showing the OPEN button in READY state" src="https://github.com/user-attachments/assets/36941d38-f2cb-416b-93d5-c0da9dc82683" />
# Smart Access

A one-button web app that opens the main entrance door of a building from a phone.
Arabic-first, right to left, one screen, nothing to learn.

**Live app:** https://gsj0.github.io/B-80/

## What it is

You sign in with an email and password, the page tells you whether it can reach the cloud, and a single **OPEN** button sends the command. Everything else is feedback: the door state, the time of the last command, and how fast the cloud answered.

There is no sensor on the door. The app can tell you the command was delivered and that the device acted on it. It cannot tell you the door physically swung.

## How it works

```
phone (this page)
   │  writes true to /relay1
   ▼
Firebase Realtime Database
   │  pushes the value down to the device
   ▼
ESP32 inside the building
   │  energises the relay for about two seconds
   ▼
door opener
```

The important part: **the page never writes `false`.** The ESP32 does, as soon as it has pulsed the relay. The device owns the reset, so the value in the database is only `true` while the door is actually being opened.

That one rule drives the whole interface:

- While `/relay1` is `true`, the screen shows **OPENING**.
- When the device writes `false` back, the screen returns to **READY**.
- If the device never answers, a 15 second watchdog gives up, shows **NO RESPONSE**, and offers **RETRY**. Retry clears the stale command first so the device sees a real change.

## What you need

- An ESP32 board with Wi-Fi, and a relay module rated for whatever the door opener expects on its trigger input. The wiring depends on the existing door system, so check its manual before connecting anything.
- A 5V supply for the board and relay.
- A Firebase project. The free plan is enough.
- A GitHub account, for GitHub Pages.
- Optional: a WebView wrapper, if you want it as an app icon instead of a browser bookmark.

## The device side

This repository contains only the web page. The sketch on the ESP32 is not published here, but whatever you write has to do four things:

1. Connect to Wi-Fi and to the same Firebase project.
2. Subscribe to `/relay1`.
3. When it reads `true`, energise the relay for a couple of seconds, then de-energise it.
4. Write `false` back to `/relay1`, so the app knows the door was handled.

Step 4 is not optional. Without it the page stays on OPENING and then reports NO RESPONSE.

## Build it yourself

### 1. Create the Firebase project

Console, new project. Add a **Web app** to it and copy the config object it gives you. That config is not a secret; it is public in every Firebase web app.

### 2. Turn on email and password sign-in

Authentication → Sign-in method → Email/Password → enable.

Leave client sign-up **on** if you want the admin panel to add residents: the panel creates their accounts from the page, so with "Enable create (sign-up)" off, its Add user fails and you add people from Authentication → Users instead.

Sign-up is not what protects the door, the rules are. With the base ruleset in step 4, any account that can be created can open the door; the stricter `relay1` rule there closes that.

### 3. Create your user

Authentication → Users → Add user. Use an email address you actually control: it is the only way back in if you forget the password. Verify it while you are there.

Copy the **UID** it generates. You need it in the next step, and again in step 5 to mark this account as the building admin.

### 4. Create the Realtime Database and lock it down

Realtime Database → Create database → pick the region closest to the building.

Then Rules. The page uses four paths — `/relay1` (the door command), `/users` (who is allowed), `/blocked` (who is cut off) and `/history` (the open log) — and the rules below give each one the access it needs:

```json
{
  "rules": {
    ".read": "auth != null",
    "relay1": {
      ".write": "auth != null && !root.child('blocked').child(auth.uid).exists()"
    },
    "history": {
      ".write": "auth.uid === 'YOUR_UID_HERE'",
      "$entryId": {
        ".write": "auth != null && !data.exists() && newData.exists() && !root.child('blocked').child(auth.uid).exists()"
      }
    },
    "users": {
      ".write": "auth != null && auth.uid === 'YOUR_UID_HERE'"
    },
    "blocked": {
      ".write": "auth != null && auth.uid === 'YOUR_UID_HERE'"
    }
  }
}
```

Replace `YOUR_UID_HERE` with the UID from step 3. In plain terms:

- Any signed-in user can read.
- Any signed-in user who is not blocked can open the door.
- A resident may add one log entry when they open the door; deleting an entry, or wiping the log, is admin-only.
- Only the admin can change the user list or the block list, so nobody can let themselves in or lift their own block.

The ESP32 signs in with the database secret, which bypasses rules, so it needs no rule of its own.

**Stricter option.** With the rules above, an account created by anyone who finds the page can open the door, because the only check is "signed in". To require that the account is on the user list, replace the `relay1` block with:

```json
"relay1": {
  ".write": "auth != null && root.child('users').child(auth.uid).exists() && !root.child('blocked').child(auth.uid).exists()"
}
```

Then residents must be added from the admin panel, which writes `/users` — adding them from the Firebase console leaves them unable to open the door. Test it before you hand a building over: create an account outside the panel and confirm it cannot open.

Publish the rules, then check them from a browser: opening `https://YOUR_PROJECT_ID-default-rtdb.YOUR_REGION.firebasedatabase.app/relay1.json` in a private window must return `Permission denied`. If it returns `false` or `null`, the rules are open and your door is public.

### 5. Put your building's values in the page

Everything that differs per building lives in one object at the top of `index.html`, in a `<script>` in the head, called `BUILDING`:

```js
const BUILDING = {
  nameAr: "عمارة 80",          // the Arabic name on the login screen and above the door button
  nameLatin: "BAB 3OMARA",     // the small Latin name in the header; "" hides it
  // No admin email and no password live in this file. The admin is the account
  // whose UID sits under /admins in the database (see the end of this step).
  timeZone: "Africa/Cairo",    // the clock in the open log
  firebase: {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.YOUR_REGION.firebasedatabase.app",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
  }
};
```

That object is the only place a new building differs: no other line in the page needs editing. The Firebase config is not a secret; it is public in every Firebase web app.

One more thing in the console, in Realtime Database → Data: create `admins`, then a child named with your UID from step 3, with the value `true`. That node is what opens the admin panel for your account. No password is stored in the page either: when the panel adds a resident it generates a random password for that one account, then sends the Firebase reset email so the resident sets their own.

The database path is one line, if you ever want to change it:

```js
const relayRef = database.ref("/relay1");
```

A step-by-step install guide in Arabic (Firebase project, rules, admin account, deploy, ESP32, the checks to run at the end) is kept by the project owner.

### 6. Deploy it to GitHub Pages

Put `index.html`, `manifest.json` and the `icons/` folder in a public repository. Settings → Pages → Source: deploy from the `main` branch, root folder.

In `manifest.json`, set `name`, `short_name`, `start_url` and `scope` to the new repository (`/YOUR_REPO/`), or the icon added to a phone opens the wrong page.

There is no build step. Push and GitHub publishes it, usually in under a minute. Your app is then at `https://YOUR_USERNAME.github.io/YOUR_REPO/`.

One gotcha: if you edit the file through GitHub's upload page while a file with that name already exists, it may add a second file instead of replacing it. Edit the file in the browser editor, or use git.

### 7. The ESP32

Create the project, wire the relay to the trigger input of the door opener, and flash a sketch that does the four steps above. Give the device its own credentials, and never commit them.

### 8. Optional: an app icon

If a browser bookmark is not enough, wrap the URL in a minimal Android WebView activity: one `MainActivity`, JavaScript and DOM storage enabled, immersive full screen. It is about thirty lines of Java and it builds as a debug APK without Android Studio.

Because it loads the page remotely, updating the door app never requires rebuilding or reinstalling the app.

## Running and updating it

Edit `index.html`, commit to `main`, and wait about thirty seconds. Reload the page on the phone. The Android app picks the change up on its next launch, no reinstall.

## Things that will bite you

- **The device must write `false`.** If it does not, the UI hangs on OPENING and then reports NO RESPONSE. That is the app being honest, not broken.
- **A command can sit in the database.** If the phone drops connection between the tap and the send, Firebase can deliver the command when it reconnects. Treat an unexpected door opening as this, not as a ghost.
- **Sign-up left on is the real hole.** The API key in the page is public by design; the rules are the lock. Check them with the URL test in step 4, and use the stricter `relay1` rule for any building you hand to someone else.
- **The account email matters.** It is the only way to reset the password. Use a mailbox you control.
- **No sensor.** The app cannot confirm the door opened, only that the device took the command.

## What is in the repo

```
index.html      the whole app: markup, styles, script
manifest.json   installable web app metadata
icons/          app icons
```

## Licence

Personal project. Ask before reusing.
