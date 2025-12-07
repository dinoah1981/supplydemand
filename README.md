# 👟 Sneaker Drop Market

A real-time multiplayer classroom economics game to teach supply and demand.

**Works on Chromebooks, phones, tablets — any device with a browser!**

---

## 🚀 Quick Setup (5 minutes)

### Step 1: Create Firebase Project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Create a project"** (or "Add project")
3. Name it something like `sneaker-market`
4. Disable Google Analytics (not needed) → **Create Project**
5. Wait for it to finish, then click **Continue**

### Step 2: Create the Database

1. In the left sidebar, click **"Build"** → **"Realtime Database"**
2. Click **"Create Database"**
3. Choose any location (default is fine)
4. Select **"Start in test mode"** → **Enable**

### Step 3: Get Your Config

1. Click the **⚙️ gear icon** (top left) → **Project settings**
2. Scroll down to **"Your apps"** section
3. Click the **`</>`** (Web) icon
4. Enter any app nickname (e.g., "sneaker-game") → **Register app**
5. You'll see a code block with `firebaseConfig` — **copy those values**

### Step 4: Add Config to the Game

Open `index.html` and find this section near the top:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
    projectId: "YOUR_PROJECT",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "123456789",
    appId: "YOUR_APP_ID"
};
```

Replace each `YOUR_...` value with your actual Firebase config values.

### Step 5: Deploy to GitHub Pages

1. Create a new repository on GitHub
2. Upload `index.html` and `README.md`
3. Go to **Settings** → **Pages**
4. Under "Source", select **"Deploy from a branch"**
5. Choose **main** branch → **Save**
6. Your game will be live at: `https://yourusername.github.io/repo-name/`

---

## 🎮 How to Play

### Teacher

1. Open the game URL on your computer (project on the board)
2. Click **"Teacher: Start New Game"**
3. Set your class size and click **Start Game**
4. Share the **6-letter game code** with students
5. Watch students join in real-time
6. Click **"Start Trading Round"** when ready
7. Give students 3-4 minutes to negotiate trades
8. Click **"End Round"** to see results
9. Run additional rounds with **Supply Shock** or **Demand Shock**

### Students (on Chromebooks/phones)

1. Open the same game URL on their device
2. Click **"Student: Join Game"**
3. Enter the **game code** from the board
4. Enter their name and **pick a card**
5. See their role: Buyer (max price) or Seller (min price)
6. Find a trading partner and negotiate!
7. Record the trade in the app when they agree on a price

---

## 📊 Learning Objectives

- **Discover equilibrium price** by observing where trades cluster
- **Understand market failures** — why some buyers/sellers can't trade
- **See supply shocks** — what happens when more supply enters the market
- **See demand shocks** — what happens when more buyers want the product
- **Connect to real markets** — sneaker drops, concert tickets, housing

---

## 🔧 Troubleshooting

### "Firebase Setup Required" screen appears
- You haven't added your Firebase config yet
- Follow Steps 1-4 above

### Students can't find the game
- Make sure they're entering the code exactly (case-insensitive)
- Check that the teacher's game is still active
- Verify Firebase is in "test mode"

### Database permission denied
- Your test mode may have expired (30-day limit)
- Go to Firebase Console → Realtime Database → Rules
- Change rules to:
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

---

## 📝 Tips for Teachers

1. **Project your screen** so students can see the game code and live dashboard
2. **Give 3-4 minutes** per trading round — creates urgency
3. **Encourage secrecy** — students shouldn't reveal their card values
4. **Debrief after each round:**
   - "Where did most trades happen?" (equilibrium)
   - "Who couldn't trade? Why not?" (surplus/shortage)
   - "What happened when we added more buyers?" (demand shift)

---

## 📄 License

Free for educational use. Built for Comp Sci High economics curriculum.
