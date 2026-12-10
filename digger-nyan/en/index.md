---
layout: default
lang: en
brand: Lilygames Privacy Policy
repo_label: Policy repository
title: Digger Nyan Privacy Policy
description: How Digger Nyan stores progress on your device, how its Google Play build shows ads (Google AdMob) and collects usage statistics (Firebase Analytics), and your privacy choices.
permalink: /digger-nyan/en/
---

# Digger Nyan Privacy Policy

[한국어](../)

- Effective date: 10 December 2026
- Public developer: Lily Games (릴리게임즈) / Operator: Lily S&C (릴리에스앤씨)
- Contact: <lilygames@lilysnc.com>
- Website: https://lilygames.lilysnc.com
- Service: Digger Nyan / 냥파팡 (Android package: com.lilysnc.diggernyan)

## 1. Scope and summary

This policy applies to the Digger Nyan Android app distributed on Google Play. Game progress and settings are stored **only on your device**; the developer runs no server, login, or account. To offer the game for free, the app shows **Google AdMob** (Google Mobile Ads SDK) interstitial ads, and to improve the game it collects anonymous usage statistics with **Firebase Analytics** (Google Analytics for Firebase). Sections 3 and 4 describe what those SDKs process.

This policy website is hosted on GitHub Pages. Hosting data processed when you visit this page is separate from gameplay inside the app. Builds for other platforms (such as the web) do not include the advertising or analytics SDKs and are not covered by this policy.

## 2. Gameplay and device storage

The app stores the following in Android app-private storage (WebView local storage and Capacitor Preferences):

- Best score
- Whether the tutorial has been completed
- Sound effect and music settings
- App error diagnostics (the last 20 entries, device only)

This data is used only to continue the game and keep your settings. It is not uploaded to a developer server or synced to the cloud. You never create an account or enter a name, email address, or phone number. The time used to space ads is kept in memory only and is not stored.

## 3. Advertising (Google AdMob)

| Ad | Where | What you receive |
| --- | --- | --- |
| Interstitial | When starting a run from Home and when restarting from the result screen, at least 60 seconds after the previous interstitial closed (never during play or the tutorial) | — |

To request, show, and measure ads and to prevent fraud, the Google Mobile Ads SDK collects and shares with Google your **advertising ID**, approximate location inferred from your IP address, device and app information (model, OS version, app version, language), ad request, impression, and click data, and diagnostics. Google acts as an independent controller for this processing under its own policies.

- [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites)
- [Google Privacy Policy](https://policies.google.com/privacy)

Ads need an internet connection. You can play offline; without a connection no ad is loaded and the run starts at once.

The app does not access your location, contacts, photos, camera, or microphone.

## 4. Analytics (Firebase Analytics)

The app records the following usage events with Google Analytics for Firebase: app launch, loading finished, run start/pause/resume/end and game over (depth reached, score), screen changes, ad request/impression/failure, and app errors (error kind, message, location). Each event carries the app version, the platform name, and a session identifier created fresh on every launch.

For this, the Firebase Analytics SDK processes an app instance ID, device and app information (model, OS version, language, screen size), approximate location inferred from your IP address, and the time of use. No identity data such as your name or email is recorded; the developer uses these statistics only to improve balance and stability, never to personalise ads.

- [Privacy and Security in Firebase](https://firebase.google.com/support/privacy)

## 5. Advertising consent and your choices

- **European Economic Area, United Kingdom, Switzerland:** where the app is distributed there, Google's consent message (User Messaging Platform) is shown before any ad request. If you decline, only non-personalised (limited) ads are requested. (The initial release is distributed in South Korea only.)
- **All regions:** in Android Settings → Privacy → Ads you can delete or reset your advertising ID, which stops personalised ads based on it.

## 6. Information you provide when contacting us

If you email us, we use your sender address, the message, and anything you attach to answer you and resolve the issue. Please do not send ID documents, passwords, or other sensitive data we did not ask for. We keep contact data for as long as needed to handle the request and any follow-up, then delete it, unless a legal retention duty applies.

## 7. Third-party providers and international processing

| Provider | Role and data processed |
| --- | --- |
| Google (Google Mobile Ads / AdMob) | Serving interstitial ads, measurement, fraud prevention. Advertising ID, IP address, device and app information, ad interaction data. |
| Google (Firebase Analytics) | Anonymous usage and error statistics. App instance ID, device and app information, IP address, usage events. |
| Google (Google Play) | Distribution, installation, and updates on Google Play, under Google's policies. |
| GitHub | GitHub Pages hosting of this policy. Visiting the page may expose your IP address and request data to the hosting provider. |

Depending on where these providers operate, data may be processed outside South Korea, including in the United States. See each provider's policy for processing locations, retention, and safeguards.

- [Google Privacy Policy](https://policies.google.com/privacy)
- [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

The developer does not sell game data.

## 8. Retention, deletion, and your choices

- **Device data:** best score, settings, and diagnostics stay on the device until you clear the app's data or uninstall it (Android Settings → Apps → Digger Nyan). The developer cannot access or delete data that exists only on your device.
- **Advertising and analytics data:** data processed by Google follows Google's retention periods (Firebase Analytics events: up to 14 months by default) and rights procedures; manage personalised ads through the advertising ID setting above.
- **Website access logs:** data processed by GitHub follows GitHub's policy and rights procedures.

For access, correction, deletion, or other rights under applicable law regarding data the developer holds (such as contact emails), or any privacy question, contact <lilygames@lilysnc.com>.

## 9. Children and security

The game is not directed at children under 13 and does not ask for age, date of birth, or contact details. Local data uses app-private storage. The developer operates no account or profile database.

## 10. Changes to this policy

When features or data processing change, this page and any required store disclosures are updated before the release that contains the change.

## Change log

- 2026-12-10: First policy for Digger Nyan on Google Play: on-device storage, Google AdMob interstitial ads, Firebase Analytics usage statistics.
