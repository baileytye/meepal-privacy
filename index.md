# Pocket Meepal Privacy Policy

Last updated: 26 December 2026

Pocket Meepal ("the app", "we") is a board game companion app for Android and iOS (iPhone and iPad). This policy explains what data the app handles. The app has no ads and does not use your advertising ID. No account is needed to use it.

## Data stored on your device

The data you enter is stored on your device: plays, players, groups, scores, notes, custom stats, campaigns, live plays, score cards, and your game collection with its ratings, comments and purchase info. It is not uploaded anywhere unless you use one of the optional features below. Uninstalling the app deletes the copy on your device.

## Backup (optional)

A backup holds your player groups and their members, game tools and score cards, custom stats, goals, per-game preferences and app settings, plus when it was made, the app version and your device model. Plays, the live play, your game collection and your BGG sign-in are not included.

- **Google Drive**: if you connect Google Drive, backups are saved in the app's private folder in your own Drive. The app can only access that folder, not your other files. We cannot see these backups. They are made when you ask, about once a day and after changes; the newest three are kept. You can delete them or disconnect in Settings. The app's use of Google Drive data follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements.
- **iCloud (iPhone)**: if you turn on the iCloud backup, backups are saved in the app's private area of your own iCloud (CloudKit private database). Only you, signed in to your Apple account, and this app can read them. We cannot see these backups. They are made when you ask, about once a day and after changes; the newest three are kept. You can delete them or disconnect in Settings.
- **Cloud sync (invite only)**: invited users can sign in with Google to back up and sync the same data across devices. It is stored in Google Cloud Firestore under your account. Sign-in uses Firebase Authentication, which stores your email address, name and an account identifier.

## Deleting your account and cloud data

In the app, open Settings, Account, and choose to delete your account. This removes your cloud data and sign-in account. If you no longer have the app, email bowtye.meepal@gmail.com from the account's address and we will delete both within 30 days.

## Sharing plays with people nearby (optional)

You can send plays to another phone nearby or as a file. This goes directly between devices when you start it, and includes the plays you choose with their player names, scores and notes, plus the saved score cards of those games. We do not receive it. The same goes for the setup of a custom stat you choose to share (its filters, with game names and BGG ids; never your name, BGG account, saved groups, places or other people’s names unless the stat is about them).

## Watching live (optional, Android)

You can show your live play to phones nearby while the game is going on. It is off until you turn it on, and the data goes directly between the phones over Google's Nearby Connections. We do not receive it.

- **What watchers see**: the game, date, location and notes (with campaign, scenario, score details, expansions, teachers and AI players), the players with their names, BoardGameGeek usernames, scores and teams, the timer, the live play's dice, timers and randomizers, and the address of the game's cover image, which the watcher's phone downloads. When you save the live play, watchers get the finished play (without ratings) and can choose to import it into their own plays.
- **What a watcher sends**: their phone's model name and, if they have set who they are in the app, their name and BoardGameGeek username, so you can add them as a player.
- **Stored on the sharing phone**: whether sharing is on, a random id, for each phone you let in its model name and a random token so it can return without a new code, and unused invite keys. This is replaced when the live play is saved or discarded.
- **Stored on the watching phone**: the random id and token of up to 20 phones it has watched. The live play is not stored while you watch. The finished play is kept until you import it or leave its review, so it is not lost if the app closes; once imported it is one of your plays, handled like any other (including backup and BoardGameGeek sync if you use them).

These ids, tokens and keys are left out of iPhone backups and of Android backup and phone-to-phone transfer.

**Invite links**: an invite is a link, also shown as a QR code, on our web address (Firebase Hosting, by Google). It holds the sharing phone's random id and a one-time key that lets one phone in without a code, so only give it to people you want watching. It holds nothing about the play. With the app installed the link opens in the app. Without it, the link opens our web page, so Google receives the link and your IP address as with any web page; on Android the page then sends you to Google Play with the random id, without the key.

## BoardGameGeek (optional)

If you choose to connect BoardGameGeek (BGG):

- You sign in on BGG's own login page, shown inside the app. The app never sees or stores your password.
- After sign-in, the app keeps your BGG session cookies on your device so it can talk to BGG for you. They are left out of iPhone backups and of Android backup and phone-to-phone transfer.
- The app sends requests to BGG to import your collection and plays, and, when you edit, add or remove items, or log plays, to send those changes to your BGG account. It also downloads BGG's public game list for search.
- What BGG does with that data is governed by [BGG's privacy policy](https://boardgamegeek.com/privacy). Pocket Meepal is not affiliated with or endorsed by BoardGameGeek.

You can sign out of BGG in the app at any time, which removes the stored session.

## Game details

To show a game's description, ratings, player counts and similar details, the app asks our server (running on Google Cloud) for them. The request contains the BoardGameGeek ids of those games, not your name, BoardGameGeek account or anything you entered. Our server gets the details from BoardGameGeek and keeps a temporary copy for everyone. As with any internet request, Google's servers see your IP address, which our server also holds in memory for a short time to limit too many requests. You do not need an account or a BoardGameGeek sign-in for this.

To keep others from misusing the server, the app uses Firebase App Check, which asks Google Play Integrity (on Android) or Apple App Attest (on iPhone) to confirm that the request comes from a genuine copy of the app. Google and Apple receive technical information about the app and device for this check.

## Usage, crash and performance data

The app uses Google Firebase (Analytics, Crashlytics and Performance Monitoring) to understand which features are used and to find crashes and slow screens. This sends Google technical data such as device model, Android version, app version, screens and actions used (for some actions, such as adding a game, this includes the BoardGameGeek id of the game), approximate region derived from your IP address, crash stack traces, performance timings and an app installation identifier. It does not include your plays, notes or other content you enter. See [Google's Firebase privacy information](https://firebase.google.com/support/privacy).

## App configuration and monthly challenges

The app downloads its settings from Google Firebase Remote Config: which features are switched on and the monthly challenges (the same for everyone). To do this it sends Google an anonymous Firebase installation identifier and technical data such as the app version, device language and country. Nothing about your plays is sent; your progress on a challenge is worked out on your device. The last downloaded settings are kept on the device so the app works offline. Challenges you earn are stored with your other achievement settings on the device (and in your cloud backup and sync if you sign in).

## On-device AI (optional)

On supported devices, the app can use Google's on-device model (Gemini Nano through ML Kit GenAI) to help fill in a play or stat from a text description. The text is processed on your device. The app downloads the model from Google once, if you choose to turn the feature on.

## Voice dictation (optional, Android)

You can speak a description of a play instead of typing it. This uses your device's system speech recognizer (for example Google's), which may send the audio to its provider to turn it into text. So that it gets names right, the app gives the recognizer hints that include game names, player names and group names from your data. The recognizer's provider handles this under its own privacy policy. Pocket Meepal does not receive or store the audio.

## Score sheet photos (optional, Android)

You can scan a paper score sheet from a photo to set up a score card. The text is read on your device; the photo is not sent to us or anyone else.

## Permissions

- **Internet and network state**: BGG features, game details, backup, downloads, app configuration, usage and crash reports.
- **Notifications**: downloads, timers and live play reminders.
- **Vibration**: timer and dice feedback.
- **Bluetooth, nearby devices, Wi-Fi, local network, and location on older Android versions**: finding nearby phones to share plays and watch live plays. The app does not use these to record or send where you are.

## Sharing and selling

We do not sell your data and we do not share it with anyone, except the services described above (BoardGameGeek at your request, and Google for backup, sign-in, usage, crash and performance data, app configuration, game details and app verification; Apple for app verification on iPhone).

## Children

Pocket Meepal is not directed at children under 13 and we do not knowingly collect their personal information.

## Your choices

You can delete your data by clearing the app's storage or uninstalling it. You can delete your backups and account in Settings. You can disconnect BGG by signing out. Data already on BGG is managed through your BGG account.

## Changes

If this policy changes, we will update the date above and publish the new version at the same address.

## Contact

bowtye.meepal@gmail.com
