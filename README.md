# Steno.iPad 🎙

AI-powered meeting transcription, summaries, action items & exports.
Built with React + Claude (Anthropic API).

---

## 🚀 How to Deploy to GitHub Pages (Step-by-Step)

### Step 1 — Create a GitHub account
1. Go to https://github.com
2. Click **Sign up**
3. Enter your email, create a password, choose a username
4. Verify your email

### Step 2 — Create a new repository
1. Once logged in, click the **+** icon (top right) → **New repository**
2. Name it exactly: `steno-ipad`
3. Set it to **Public**
4. Leave everything else as default
5. Click **Create repository**

### Step 3 — Upload the files
1. On your new repository page, click **uploading an existing file**
2. Drag and drop ALL of these files into the upload area:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `README.md`
3. Scroll down and click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to your repository **Settings** (tab at the top)
2. Scroll down to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Under **Branch**, select **main** and folder **/ (root)**
5. Click **Save**

### Step 5 — Get your live URL
After 1–2 minutes, your app will be live at:
```
https://YOUR-USERNAME.github.io/steno-ipad/
```
Replace `YOUR-USERNAME` with your actual GitHub username.

---

## 📱 Install on iPhone / iPad Home Screen

1. Open your live URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share button** ⬆ at the bottom of the screen
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add** — done!

The app will appear on your home screen and open fullscreen like a native app.

---

## 🔑 API Key

This app calls the Anthropic Claude API for transcription and summarisation.
The API key is handled by the Claude.ai environment when running as an artifact.

**For standalone deployment**, you will need to add your own Anthropic API key.
In `index.html`, find the `fetch` call to `https://api.anthropic.com/v1/messages`
and add your API key to the headers:

```javascript
headers: {
  "Content-Type": "application/json",
  "x-api-key": "YOUR_API_KEY_HERE",
  "anthropic-version": "2023-06-01"
}
```

Get an API key at: https://console.anthropic.com

> ⚠️ Note: Exposing an API key in a public GitHub repository is not recommended
> for production. For a secure setup, a developer should add a simple backend
> proxy to keep the key private.

---

## Features
- 🎙 Live audio recording with pause/resume
- 📁 Upload existing audio files
- 🤖 AI transcription with timestamps & speaker labels
- 📋 AI summaries with key decisions
- ✅ Action item extraction
- 💬 Key quote highlighting
- 📝 Edit transcripts inline
- 💾 Session history (saved locally on device)
- 🔍 Search & filter past sessions
- 📄 Export to PDF or Word (.docx)
- ✉️ Email transcripts directly
- 📱 Installable PWA — works like a native app

---

Made with Claude · Anthropic
