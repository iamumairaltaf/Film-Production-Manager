# Production Manager – Pro (PWA)

Your app is now a full Progressive Web App:
- Works offline after first load
- Installable on phone, tablet, and desktop (Add to Home Screen)
- All data saved locally on the device (localStorage) — nothing leaves your device, no server needed

## Files in this folder
- `index.html` – your app
- `manifest.json` – app metadata (name, icons, colors)
- `service-worker.js` – makes offline mode work
- `icons/icon-192.png`, `icons/icon-512.png` – app icons

---

## STEP 1: Create a GitHub account (2 min)
1. Go to https://github.com/signup
2. Enter your email, create a password, pick a username
3. Verify your email (check inbox for a code)

## STEP 2: Create a repository
1. Once logged in, click the **+** icon (top right) → **New repository**
2. Name it: `production-manager` (or anything you like)
3. Set it to **Public**
4. Click **Create repository**

## STEP 3: Upload your files
1. On the new repo page, click **uploading an existing file**
2. Drag in ALL files from this folder (keep the `icons` folder structure — you may need to create the `icons` folder in GitHub's web UI by uploading files with path `icons/icon-192.png`)
3. Click **Commit changes**

## STEP 4: Deploy to Vercel (free)
1. Go to https://vercel.com/signup
2. Click **Continue with GitHub** (sign in with the account from Step 1)
3. Click **Add New → Project**
4. Select your `production-manager` repository → **Import**
5. Leave all settings as default → click **Deploy**
6. Wait ~30 seconds. You'll get a live URL like:
   `https://production-manager-yourname.vercel.app`

## STEP 5: Install it on your phone/tablet
1. Open the Vercel URL on your phone in Chrome (Android) or Safari (iOS)
2. **Android/Chrome:** tap the ⋮ menu → "Add to Home screen" or "Install app"
3. **iPhone/Safari:** tap the Share icon → "Add to Home Screen"
4. The app icon now appears on your home screen and opens full-screen like a native app — and works with airplane mode on.

## Future updates
Whenever you want to change the app later, just edit the file and re-upload to GitHub (or push via git) — Vercel automatically redeploys within seconds.

## Notes on data
- All your projects/scripts are stored in the browser's localStorage on that specific device/browser.
- This means: data does NOT sync between your phone and laptop automatically. Each device keeps its own local copy.
- Use the app's built-in **Export (JSON)** button regularly to back up your projects, and **Import** on another device if you want to move data across devices manually.
