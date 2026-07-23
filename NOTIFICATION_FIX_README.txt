# ram4health notification fix

Upload every file in this folder to the top level of the existing
GitHub repository, replacing the current files.

Changes:
- Uses ServiceWorkerRegistration.showNotification() for mobile Chrome.
- Adds a Test reminder button.
- Plays an in-app ring and vibration.
- Sends reminders 30, 20 and 10 minutes before, and again at dose time.
- Uses a new offline-cache version so Chrome retrieves this update.

Important web limitation:
The installed GitHub Pages shortcut must remain open/running for scheduled
JavaScript reminders to be dependable. A static GitHub Pages site does not
have a server sending Web Push messages when the app is fully closed.
