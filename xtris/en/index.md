---
layout: default
title: XTRIS Privacy Policy
description: How XTRIS uses device storage and Google Play Games leaderboards, and your privacy choices.
permalink: /xtris/en/
---

# XTRIS Privacy Policy

[한국어](../)

- Effective date: 15 October 2026
- Public developer: Lily Games (릴리게임즈) / Operator: Lily S&C (릴리에스앤씨)
- Contact: <lilygames@lilysnc.com>
- Website: https://lilygames.lilysnc.com
- Service: XTRIS (Android package: com.lilysnc.xtris)

## 1. Scope and summary

This policy applies to the XTRIS Android app distributed through Google Play. This release does not use advertising, a developer-operated backend, or a separate analytics service. Game progress is stored on your device. However, leaderboard scores may be sent to Google when you are signed in to Google Play Games Services (“Play Games”), so not all information stays exclusively on the device.

This privacy policy website is hosted on GitHub Pages. Hosting-related processing when you visit this website is separate from local gameplay inside the app. Releases for other platforms are outside this policy's scope.

## 2. Gameplay and device storage

The app stores the following in Android app-specific storage using Capacitor Preferences:

- The current board, remaining pieces, and score in progress;
- Streak records and gameplay statistics;
- The device's best score; and
- The mute setting.

This information supports resuming play, displaying scores, and remembering your sound preference. Board, piece, and settings data are not uploaded to a developer server or synchronized as a cloud saved game. Best scores sent to a leaderboard are handled separately as described below. You do not need to create an account with us or enter your real name, email address, or phone number to play.

## 3. Play Games sign-in and leaderboards

The app uses Google's Play Games SDK to check authentication, submit scores, and display Google's leaderboard interface.

- Google may sign you in automatically depending on your Play Games settings and account status. The app's own request for interactive sign-in occurs when you choose to open the leaderboard.
- If you are already signed in, the app may submit the device's best score when a game ends. It may also submit the device's best score when you open the leaderboard. There is not a separate confirmation prompt for every submission.
- The app passes a leaderboard identifier and score to Google's SDK. Google associates this with your Play Games player account to provide rankings and records.
- Your Play Games profile name or image, score, and rank may appear in Google's leaderboard interface and may be visible to other players depending on profile visibility and service settings.
- The current app integration checks whether you are authenticated; it does not separately retrieve your profile name, image, email address, or Google account password and store them on a developer-operated server. Displaying a profile in Google's interface is distinct from us collecting that profile in our own database.

Google may process account, device, and service-use information under its own policies to provide, secure, and operate its services. We do not control all processing performed by Google's SDK. You can play locally without signing in or when the leaderboard is unavailable. Sign-in, automatic sign-in, per-game accounts, and profile visibility can be managed through Play Games or Google account settings.

## 4. Advertising, analytics, and device access

Advertising is disabled in this Google Play release: the app does not request or display ads. We do not use a separate user-behavior analytics SDK or developer-operated analytics server. This does not mean that Play Games and Google Play process no information to operate their own services.

Gameplay does not require access to your location, contacts, photos, camera, or microphone. Internet access is used for services such as Play Games and external pages. Do not enter your Google account password into the game.

## 5. Information you provide for support

If you email us, we use your sender email address, message, and any attachments you choose to provide to respond and resolve the issue. Please do not send unnecessary identity documents, passwords, or sensitive personal information. We retain correspondence for handling the request and necessary follow-up, and delete it when no longer needed. If retention is legally required, we retain information to the extent necessary for that obligation. We do not promise a fixed number of retention days.

## 6. External providers and international processing

| Provider | Role and processing |
| --- | --- |
| Google | Google Play distribution and Play Games authentication, profiles, scores, and leaderboards, subject to Google's policies and account settings. |
| GitHub | Hosting this policy on GitHub Pages. The hosting provider may process your IP address and web-request information when you visit the page. |

Visiting this page does not upload the game's local saved data to GitHub. Support email also passes through service providers needed to deliver email. Information may be processed outside South Korea depending on these providers' infrastructure and operations. Consult their policies for processing locations, retention, and safeguards.

- [Google Privacy Policy](https://policies.google.com/privacy)
- [How Google retains data](https://policies.google.com/technologies/retention)
- [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

We do not sell game data or provide it for advertising targeting.

## 7. Retention, deletion, and your choices

- **Device data:** Progress is updated as you play, and the resumable save for a completed game is removed. Best scores, sound preferences, and other remaining local data may persist until app data is cleared. Clear XTRIS app data in Android settings or uninstall the app to remove local storage. This can cause irreversible loss of progress.
- **Google's records:** Uninstalling the app or clearing local storage does not itself delete submitted scores or your Play Games profile from Google. Google's retention policies apply; we cannot promise a particular deletion time for data Google manages. Play Games settings provide controls to delete data for a specific game or delete your Play Games profile. See [Delete your Play Games profile and data](https://support.google.com/googleplay/answer/9130646). Scores may be submitted again if you subsequently play using the same account.
- **Sign-in choices:** You can change Google's per-game sign-in and automatic sign-in settings. Without sign-in, leaderboard functions may be unavailable, but local gameplay remains available.
- **Website access records:** Information processed by GitHub is subject to GitHub's policies and privacy-request procedures. Clearing game data does not delete those records.

For privacy questions or requests to access, correct, delete, or restrict information we control under applicable law, contact <lilygames@lilysnc.com>. We cannot remotely access or delete information stored only on your device. For information controlled by Google or GitHub, you may need to use that provider's account, support, or privacy procedures; we can direct you to those procedures where appropriate.

## 8. Children and information protection

Local gameplay does not ask for your age, birth date, or contact details. We do not intentionally request personal information from children. Play Games availability may depend on Google account age and parental settings. Parents or guardians can use Google's family and account controls and contact us at the address above about concerns involving children's information.

Local data uses app-specific storage, and Android app backup is disabled in the app configuration. We do not operate a separate game-profile database or store passwords for an account with us. No device or external service can be guaranteed absolutely secure; please use device locking and Google account protection settings.

## 9. Changes to this policy

If features or data practices change, we will update this page and any required store disclosures. Before introducing new processing such as advertising in a release, we will reflect it here and provide any required notices and consent procedures.

## Revision history

- 2026-10-15: Initial Google Play XTRIS policy covering device storage, disabled advertising, Play Games leaderboards, and GitHub Pages hosting.
