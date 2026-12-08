GAMING ARCADE - HOI4 MULTIPLAYER LOBBY

WHAT'S FIXED
- Fixed JavaScript syntax errors that prevented the app from loading.
- Create Room automatically generates a GA-XXXXXX code.
- Generate Code button now switches to Create Room mode and gives feedback.
- Join Room checks the shared Firestore database when Firebase is configured.
- Invite text now includes the website URL and room code.
- Country database includes 195 sovereign-state entries (193 UN members + Palestine + Holy See).
- Cold War is included as the default mod.

IMPORTANT: ONLINE ROOMS REQUIRE FIREBASE SETUP
A static website link alone cannot synchronize room codes and players across different devices.
You must configure Firebase once:

1. Open https://console.firebase.google.com/ and create a project.
2. Add a Web App, then copy the Firebase config values into firebase-config.js.
3. In Firebase Authentication > Sign-in method, enable Anonymous.
4. Create a Cloud Firestore database.
5. Open Firestore > Rules and paste the contents of firestore.rules.txt, then Publish.
6. Upload the entire "Gaming Arcade Website" folder to Netlify Drop:
   https://app.netlify.com/drop
7. Share the Netlify URL with your friends.

ROOM FLOW
- Host selects Create Room, enters player name, and uses the generated code.
- Friends open the same public website, select Join Room, enter their names and that code.
- All devices must use the same deployed site and the same Firebase project.

SECURITY NOTE
The included Firestore rules are a simple starter configuration for a private friend group.
Anyone who can access the site and anonymously authenticate can read/write app documents.
Do not use this configuration for sensitive information or a public competitive service.
For stronger protection, add room membership validation and rate limiting before public launch.

LOCAL TEST
You can test the files with VS Code Live Server or run:
  python -m http.server 8000
Then open http://localhost:8000
Without Firebase config, local mode is only for testing on the same browser/device; it is not cross-device multiplayer.
