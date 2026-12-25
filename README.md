# Web3 Ambassador Daily Tracker

A reusable, zero-dependency browser app built with **HTML, CSS, JavaScript, and LocalStorage** (plus optional **Firebase Realtime Database** cloud sync) for managing daily Web3 ambassador submissions.

![Web3 Ambassador Daily Tracker Preview](preview.png)

## How It Works
- **Day-by-day activity log:** Filter submissions by date using the **View Day** picker (or click **Show All Days**) to inspect each day's output separately.
- **Multi-link submissions per category:** Each ambassador enters their Telegram handle and can click **`+ Add Link`** as many times as needed across three categories:
  1. Original Posts Created (X / Twitter)
  2. Comments on Official Project Posts
  3. Daily Community / Token Engagement Posts
- **Automatic daily KPIs & CSV export:** Summarizes active ambassadors, post counts, and total likes for the selected day, with one-click CSV download.
- **Works offline or shared across devices:** Runs locally in browser `localStorage` out of the box, or connects to any team's own free Firebase Realtime Database URL for live multi-device sync (using conflict-free `POST` / `GET` / `DELETE` calls and 15-second auto-refresh).

## How to Customize for Your Ambassador Group
Any team can rebrand this tracker in under a minute by editing 3 spots in `index.html`:
1. **Browser Tab Title (line 6):** Replace `<title>Web3 Ambassador Daily Tracker</title>` with your group's name.
2. **Main Page Heading & Subtitle (lines 71–72):** Replace `<h1>Web3 Ambassador Daily Tracker</h1>` and the `<p>` subtitle beneath it with your project/group name (for example, `NUMARMY_2 Ambassador Group`).
3. **Category Labels & CSV Filename (optional):**
   - Update the three `.cat-title` labels to match your official X handle or token ticker.
   - Change `ambassador_daily_report.csv` inside `exportCSV()` near the bottom of `index.html`.

## How to Enable Shared Team Sync (Multi-Device Live Updates)
1. Go to [console.firebase.google.com](https://console.firebase.google.com) → **Create a project** (free Spark plan).
2. Open **Databases & Storage → Realtime Database → Create Database** → choose **Start in test mode** → **Enable**.
3. Copy your database URL from the top of the Data tab and add `/ambassadors.json` at the end (example: `https://your-project-default-rtdb.firebaseio.com/ambassadors.json`).
4. Paste that link into the **Shared Team Sync** bar at the top of the app and click **Connect**. Every ambassador who connects the same URL can submit links from any device and see live updates automatically.
