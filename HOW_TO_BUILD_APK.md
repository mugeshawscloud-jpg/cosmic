# 📱 How to Build the APK using GitHub Actions

Follow these steps to get your APK built automatically in the cloud — **no Android Studio needed**.

---

## Step 1 — Create a GitHub Repository

1. Go to [https://github.com/new](https://github.com/new)
2. Give your repo a name, e.g. `cosmic-whispers-app`
3. Set it to **Private** or Public (your choice)
4. Click **Create repository**

---

## Step 2 — Push this project to GitHub

Open a terminal in the project folder and run:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

> Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repo name.

---

## Step 3 — Watch the build run automatically

1. Go to your GitHub repository
2. Click the **"Actions"** tab at the top
3. You will see a workflow called **"Build Android APK"** running
4. Click on it to watch the live build logs

The build takes about **5–8 minutes**.

---

## Step 4 — Download your APK

Once the build completes (green ✅):

1. Click on the completed workflow run
2. Scroll down to the **"Artifacts"** section
3. Click **`gimini-astrology-debug-apk`** to download a `.zip` file
4. Extract the zip — inside you'll find **`app-debug.apk`**

---

## Step 5 — Install on your Android phone

1. Transfer `app-debug.apk` to your Android phone
2. On your phone, go to **Settings → Security → Install unknown apps** and enable it
3. Tap the APK file to install
4. Open **Gimini - AI Astrology** 🚀

---

## 🔁 Rebuilding after changes

Every time you push new code to the `main` branch, GitHub Actions will **automatically rebuild** the APK.

You can also trigger a manual build anytime:
1. Go to **Actions** tab
2. Click **"Build Android APK"**
3. Click **"Run workflow"** → **"Run workflow"**

---

## ❓ Troubleshooting

| Problem | Solution |
|---|---|
| Build fails at `gradlew` | Check the Actions logs for the exact error |
| APK installs but shows blank screen | The Lovable project URL in `capacitor.config.ts` must be live |
| `npm ci` fails | Make sure `package-lock.json` is committed to the repo |
