---
layout: ../layouts/BaseLayout.astro
title: Privacy Policy
description: How FanBites handles your information, preferences, notifications, and purchases.
---

# FanBites Privacy Policy

**Effective date: December 30, 2026**

FanBites helps you follow sports teams, discover food promotions, and receive alerts about eligible rewards. This Privacy Policy explains how information is handled when you use the FanBites mobile application and its connected services (the “Service”).

The operator responsible for the Service is Buchmann Digital (“FanBites,” “we,” “us,” or “our”). For privacy questions or requests, contact us at [buchmann.dev@gmail.com](mailto:buchmann.dev@gmail.com).

## 1. Information We Handle

### Preferences stored on your device

The app stores your followed teams, selected market, onboarding completion, notification-request status, morning-reminder preference, and promotions you mark as claimed in local app storage. These settings allow the app to remember your choices between sessions.

FanBites does not currently require an account or provide an account-based cloud backup of these preferences. Your device or operating system may include app data in its own backups, depending on your settings. Although team selections are stored locally, selected teams are also used to subscribe your app installation to notification topics as described below.

Marking a promotion as claimed is a personal tracking feature. It does not submit a restaurant order or independently verify that a restaurant redeemed the offer.

### Location text and team searches

You can enter a city, region, or team name to find teams. FanBites does not request GPS access or collect precise device location through a location permission. A selected market or location you type may nevertheless indicate your approximate location.

The app first attempts to match your entry using its city map and team catalog. If there is no local match, it can automatically send the text you entered to our Firebase-hosted lookup endpoint after a short typing pause. That service may send the text, together with a public team catalog, to Google's Gemini API to suggest relevant teams. This fallback does not require a separate search submission or confirmation each time.

Lookup results may be temporarily cached in the app and on the server. The server's in-memory cache gives successful results a 24-hour expiration and may evict them sooner. This cache period does not describe Google's processing or retention, or infrastructure-log retention. Do not enter street addresses, sensitive information, or other information you do not want processed by this service. You can avoid the fallback by selecting a listed team or market without entering an unmatched search.

### Notifications and installation identifiers

We use Firebase Cloud Messaging and platform notification services to deliver team alerts and optional morning reminders. These services process app-installation identifiers, push-notification tokens, notification-topic subscriptions associated with selected teams and reminder settings, and technical information needed to route and deliver messages.

The app uses notification interactions to open the relevant promotion. Your device may display notification content on its lock screen, depending on your settings. Notification-topic membership can reveal which teams you follow and whether reminder topics are enabled; it is not a location-tracking feature.

### Purchases and FanBites Pro

If you view paid offerings, purchase FanBites Pro, restore purchases, or use purchase-management features, Apple App Store or Google Play and our purchase-management provider, RevenueCat, process information needed to provide those features.

This includes an anonymous RevenueCat app-user identifier, store transaction and purchase-token or receipt information, product identifiers, subscription status, entitlement information, purchase and renewal dates, and relevant app, device, and platform information. “Anonymous” here means the app does not require you to create a named FanBites account; the identifier still allows purchase-related activity to be associated with an installation or customer record.

Apple or Google handles payment details under its own policies. FanBites does not receive your full payment-card number. RevenueCat manages purchase records and SDK caching so we can determine Pro access, restore eligible purchases, and offer purchase support.

### Reports and correspondence

When you report a missing or incorrect promotion, we receive the report reason, optional notes, a request identifier used for duplicate-request handling, and identifiers for the relevant team, promotion, or game occurrence. Our backend adds applicable public promotion and team details and sends the report to our support mailbox using Resend.

The report form does not require a name or email address. Anything you voluntarily include in the notes will be included in the report email. Please do not include payment details, passwords, sensitive personal information, or another person's private information.

If you contact us separately, we receive the contact details, message contents, and attachments you choose to provide.

### Technical and service information

When the app connects to our backend or service providers, those systems process network and technical information such as IP addresses, request times, app or SDK versions, device or operating-system information, and service errors. Hosting platforms and providers may maintain operational, security, and diagnostic logs. IP addresses can indicate an approximate location even though we do not request GPS access.

The current app does not include a dedicated advertising SDK, Firebase Analytics SDK, or Firebase Crashlytics SDK. This does not mean that hosting, notification, or purchase providers process no technical or operational information.

## 2. How We Use Information

We use information to:

- Remember preferences and display relevant teams, games, promotions, and claim markers.
- Resolve location searches and suggest teams.
- Deliver requested team alerts and optional reminders.
- Display purchase offerings, process and restore purchases, and determine Pro access.
- Investigate promotion reports, correct information, and respond to support requests.
- Operate, troubleshoot, secure, and maintain the Service, including limiting abusive or duplicate requests.
- Meet legal obligations and establish, exercise, or defend legal claims.

We do not use the location-lookup feature to make decisions that produce legal or similarly significant effects about you. AI-generated suggestions may be inaccurate and do not establish promotion eligibility.

## 3. When Information Is Disclosed

We disclose information as needed to the following categories of recipients:

- **Google Firebase and Google Cloud:** hosting, Firestore app content, backend functions, messaging, and associated infrastructure and logs.
- **Google Gemini:** unmatched location-search text and public team-catalog context for team suggestions.
- **RevenueCat:** purchase and entitlement management, offerings, restoration, paywalls, and customer purchase-management tools.
- **Apple and Google:** app distribution, store billing, purchase restoration, and platform notification delivery as applicable.
- **Resend and our email service providers:** delivery and handling of promotion reports and correspondence.
- **Professional advisers, authorities, or other recipients where necessary:** to comply with applicable law, respond to valid legal process, protect rights and safety, or investigate fraud or abuse.
- **Parties to a business transaction:** if the Service is involved in a merger, acquisition, financing, restructuring, or asset transfer, subject to applicable privacy requirements.

Providers process information under their applicable agreements and privacy practices. Their retention, subprocessors, and treatment of AI inputs can depend on the service tier and account configuration. This policy does not promise that every provider immediately deletes information or excludes all submitted information from model improvement.

We do not sell personal information or share it for cross-context behavioral advertising. We do not use your team preferences or purchase records to target third-party advertisements.

## 4. Restaurants, External Links, and SMS Offers

FanBites may open restaurant apps, websites, app-store listings, or text-message claim destinations. Those services operate independently and handle information under their own privacy policies. Restaurant purchases, loyalty accounts, offer redemption, and any text messages you choose to send are handled by the relevant restaurant, service, or mobile carrier, not by FanBites.

Opening a link may disclose network information to the destination. FanBites does not need access to your restaurant login credentials or payment-card information to show an offer. Review the destination's privacy policy before providing information. Carrier message and data charges may apply to SMS offers.

## 5. Retention

Local preferences and claim markers remain in app storage until changed, cleared, or removed through your device's app-data controls, subject to operating-system backup and restoration behavior.

Server-side records, operational logs, reports, correspondence, and provider-held purchase or messaging records are retained for the periods needed to provide the relevant service, handle support and disputes, prevent abuse, and meet applicable legal or accounting requirements. Actual periods vary by record type and provider. We do not promise a single deletion deadline for all categories.

Deleting the app does not necessarily delete report emails, infrastructure logs, store transaction history, RevenueCat records, or operating-system backups. Nor does it cancel a subscription. Information retained in backups or for legal obligations may not be immediately removable.

## 6. Your Choices

- **Team and market preferences:** Change your selections in the app. Team changes update the notification topics the app requests.
- **Notifications:** Control notification permission in your device settings. Turning off notification permission stops permitted display but does not by itself guarantee deletion of an installation token or provider record.
- **Morning reminders:** Turn off morning reminders in the app's settings.
- **Location suggestions:** Select listed teams or markets instead of entering an unmatched location search if you do not want that text sent for AI-assisted lookup.
- **Local data:** Use your device's app-data controls or delete the app to remove local storage, subject to platform backup behavior. Reinstallation may restore some data or purchase access.
- **Purchases:** Manage or cancel subscriptions through the store used to purchase them or through available in-app purchase-management tools. Uninstalling FanBites does not cancel a subscription. Refunds are subject to the relevant store's rules.
- **Privacy requests:** Contact us using the details below to request access, correction, or deletion of information we can reasonably associate with you.

## 7. Privacy Rights and Legal Bases

Depending on where you live and applicable law, you may have rights to access or obtain a copy of personal information, correct it, request deletion, restrict or object to processing, receive portable information, or withdraw consent where processing relies on consent. Some jurisdictions also provide a right to appeal a denied request or complain to a privacy regulator. We will not discriminate against you for exercising applicable rights.

Where European Economic Area, United Kingdom, or similar data-protection rules apply, our legal bases depend on the processing: providing requested services and purchases; legitimate interests in operating, securing, and improving the Service and handling support; compliance with legal obligations; and consent where required, including for applicable optional permissions or processing. Where we rely on legitimate interests, those interests must not be overridden by your applicable rights and freedoms. Withdrawing consent does not affect earlier lawful processing.

To make a request, contact **[buchmann.dev@gmail.com](mailto:buchmann.dev@gmail.com)**. We may ask for limited information reasonably needed to verify and locate relevant records, such as a report reference or RevenueCat app-user identifier. Do not send a password or full payment-card number. Because FanBites has no named account system and much preference data stays on your device, we may be unable to identify or retrieve certain records. Legal exceptions and provider or store obligations may limit deletion or other requests.

## 8. Security

We use technical and organizational measures intended to protect information, including encrypted network connections and restrictions on backend access. No app, network transmission, or storage system is completely secure. Local app preferences are not intended as a secure vault for sensitive information, and you should protect your device and backups.

## 9. Children's Privacy

FanBites is not directed to children under 13, or a higher minimum age where applicable law requires it, and we do not knowingly collect personal information from children below that age. If you believe a child has provided personal information through the Service, contact us so we can investigate and take appropriate action, including deletion where required.

## 10. Changes to This Policy

We may update this policy as the Service or legal requirements change. We will revise the effective date and provide additional notice where required by law. An update to this policy does not replace consent where consent is legally required.

## 11. Contact Us

For privacy questions, requests, or complaints:

**Operator:** Buchmann Digital  
**Email:** [buchmann.dev@gmail.com](mailto:buchmann.dev@gmail.com)
