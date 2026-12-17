# What's For Dinner? — free version (GitHub Pages + Firebase)

A slot machine for deciding dinner. It is hosted free on GitHub Pages, and the shared list lives in a free Firebase database. There's no sign-in: anyone with the link can spin and edit the list.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The app |
| `config.js` | Your Firebase settings (you paste them in once) |
| `setup.html` | One-time page that copies your 69 saved restaurants and home meals into the database |
| `meals.json` | The saved list (as of Dec 16, 2026) used by `setup.html` |
| `firestore.rules` | Database rules to paste into Firebase |
| `icon.svg`, `icon-180.png` | App icon (browser tab and phone home screen) |

---

## Setup (about 20–30 minutes)

### 1. Create a GitHub account
1. Go to **github.com** and sign up (free). Your username becomes part of the web address, e.g. `yourname.github.io`.

### 2. Put the app on GitHub
1. Click **+** (top right) → **New repository**.
2. Name it `whats-for-dinner`. Leave it **Public** (free hosting requires it). Click **Create repository**.
3. On the next page, click **uploading an existing file**.
4. Unzip the folder you got from Claude and drag **all the files** into the page (not the folder itself). Click **Commit changes**.

### 3. Turn on the website
1. In the repository, go to **Settings** → **Pages** (left side).
2. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**. Click **Save**.
3. After a minute or two, the page shows your address: **https://YOURNAME.github.io/whats-for-dinner/**
4. Open it. You should see the app in **Preview mode** (sample entries). That's expected until Firebase is connected.

### 4. Create the free Firebase database
1. Go to **console.firebase.google.com** and sign in with your Google account.
2. Click **Create a project**. Name it e.g. `whats-for-dinner`. You can turn off Google Analytics. Finish creating it.
   - The free "Spark" plan is the default; no credit card is needed.
3. In the left menu, open **Build → Firestore Database** → **Create database**.
   - Pick a location near you (e.g. a US location). It can't be changed later.
   - Choose **production mode**, then create it.
4. Open the **Rules** tab, delete what's there, paste everything from `firestore.rules`, and click **Publish**.

### 5. Connect the app to the database
1. In Firebase, click the **gear** next to Project Overview → **Project settings**.
2. Under **Your apps**, click the **web icon `</>`**. Give it a nickname (e.g. `dinner`). Don't check Firebase Hosting. Click **Register app**.
3. Firebase shows a block of code with `firebaseConfig = { apiKey: ..., authDomain: ..., ... }`. Keep that page open.
4. On GitHub, open `config.js` in your repository and click the **pencil** (Edit).
5. Replace each `PASTE_...` value with the matching value from Firebase (keep the quotes). Click **Commit changes**.
   - These values are safe to be public; the rules decide what can be changed.

### 6. Copy your list in (once)
1. Wait a minute for GitHub to update, then open **https://YOURNAME.github.io/whats-for-dinner/setup.html**
2. Click **Import the list**. It should say "Done: 69 saved."
3. Open the app: **https://YOURNAME.github.io/whats-for-dinner/**. Your real list should load, and the Preview mode note should be gone.

### 7. Phone and NFC
- **NFC tag:** in NFC Tools, write a **URL** record with `https://YOURNAME.github.io/whats-for-dinner/`, test it, then lock the tag.
- **Home screen:** on iPhone, open the link in Safari → Share → **Add to Home Screen**. On Android (Chrome) → ⋮ → **Add to Home screen**. The red fork-and-knife icon appears.

---

## Good to know
- **Anyone with the link can change the list.** The repository is public, so someone who found it could find the app too. Share the link only with people you want using it.
- **Settings are per device.** "Include recent picks" is remembered on each phone separately. Secret Mode always starts off.
- **Free limits:** a household's use is far below Firebase's free daily limits.
- **The Claude version is separate.** Changes made there after the import won't carry over. Once this version works, use only this one.
- **Making changes later:** edit a file on GitHub (pencil icon) and commit; the site updates within a minute or two.
