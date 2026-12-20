# Kanari Voice
Prototype voice pitch tester: live pitch, pitch-matching game, range finder, clip analysis. Live at https://hasan101.github.io/Kanari-Voice/

## Accounts and leaderboard
Signing in and the leaderboard use a Firebase project (free Spark plan): Authentication (Email/Password, Google) and Firestore.
- The Firebase project is `kanari-voice`. Its web app settings are in `CLOUD` in `index.html` (they are public by design). With `CLOUD` empty the account button and the Leaderboard card are hidden.
- `firestore.rules` holds the security rules: paste it into Firebase console > Firestore Database > Rules.
- For the Google button, add `hasan101.github.io` under Authentication > Settings > Authorized domains.
