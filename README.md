# Family Savings (Android app)

Track savings for every family member and for savings goals.

## Features
- **Family profiles**: one card per member, showing the balance and today's saving
- **Goal profiles**: set a target amount and see a progress bar and how much is left
- **Quick-add buttons**: Rs 10, 20, 50, 100, 500, 1000, 5000, plus a Custom amount. You can undo each add.
- **"Today's Saving" badge** on every profile
- **Spend from savings**: blocks you from spending more than the balance, shows a red "Spending detected" alert and sends a notification
- **Daily reminder notification** at a time you choose, for the profiles you turn on ("Add some saving today for Ali!"). Tapping the notification opens that profile.
- **Monthly report**: how much was saved and spent last month (or any month), compared with the month before, with a 6-month bar chart. It covers the whole family and each profile.
- **Backup & restore**: export everything (with photos) to a file and restore it later.
- **App lock**: PIN and fingerprint.
- **Transfers** between profiles (not counted as saved or spent).
- **Goal deadlines** with the per-day / per-month amount needed.
- **Streaks** and a goal-reached celebration.
- **Family leaderboard** in the report.
- **Spending categories** with a donut chart.
- **Home-screen widget** with quick +10 / +50 / +100 / +500.
- **Urdu language** with right-to-left layout.
- **Profile pictures**: choose a photo from your gallery for any member or goal
- **Edit profiles**: change the name, picture, goal target, icon, colour and reminder at any time
- **Account & note**: save the account name, account number (with a copy button) and a note about where the money is kept
- Light and dark mode. Data is saved on the phone.

## How to get the APK (free, no coding)
1. Create a free account at github.com.
2. Click **+ → New repository**, name it `FamilySavings`, and click **Create**.
3. On the new repository page, click **"uploading an existing file"**. Drag in **everything inside** this folder, including the hidden `.github` folder and `gradlew`, then click **Commit changes**.
   - Tip: if the `.github` folder doesn't upload, click **Add file → Create new file**, type `.github/workflows/build-apk.yml` as the name, and paste in the contents of that file.
4. Open the **Actions** tab. A build named "Build APK" runs and takes about 5 minutes.
5. When it shows a green check, click the build. At the bottom, under **Artifacts**, download **FamilySavings-APK** (a .zip) and unzip it to get `FamilySavings.apk`.
6. Copy the APK to your phone and open it. If Android asks, allow "Install unknown apps".

## Or use Android Studio
Open this folder in Android Studio and choose **Build → Build APK(s)**.
