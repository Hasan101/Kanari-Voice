# Voice Pro
Prototype voice pitch tester: live pitch, pitch-matching game, range finder, clip analysis. Live at https://hasan101.github.io/pitch-lab/

## Accounts and leaderboard
Signing in and the leaderboard use a Firebase project (free Spark plan): Authentication (Email/Password, Google) and Firestore.
- The web app settings go in `CLOUD` in `index.html` (they are public by design). While `CLOUD` is empty the account button and the Leaderboard card stay hidden.
- `firestore.rules` holds the security rules: paste it into Firebase console > Firestore Database > Rules.
- For the Google button, add `hasan101.github.io` under Authentication > Settings > Authorized domains.
