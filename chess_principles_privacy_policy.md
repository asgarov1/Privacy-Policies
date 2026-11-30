# Privacy Policy — Chess Principles

**Effective date:** November 30, 2026

**Developer:** Javid Asgarov

Chess Principles is an educational iOS app with guided chess explanations and
practice exercises. The Foundations, Double trouble and Bishop pair are free.
Checkmates and the remaining lessons require an active Premium subscription.

## Information stored on your device

The app stores the identifiers of completed principles on your device so it can
remember your progress and unlock the next step. Practice selections and hints are
held in memory for the current session. No account is required.

The app reads your device’s preferred languages once to choose an available
translation, falling back to English if none matches. It saves that choice locally
in UserDefaults. You can change it under Settings → Language; your saved choice
takes precedence on later launches, even if the device language changes. The
language preference and device language information are not transmitted to the
developer. All lesson translations are bundled with the app.

A password-protected developer override can enable Premium on this device. The
app stores only its enabled setting locally in UserDefaults, so it persists across
launches until disabled. The entered password is held temporarily in memory and
is not saved, logged, or transmitted. This feature does not check your iCloud
identity, contact a server, or create a purchase. Disabling it preserves lesson
progress and any active paid subscription.

The app also keeps up to 300 diagnostic log entries in memory for the current app
session. These include timestamps, the app version, lesson identifiers, practice
moves and their outcomes, progress events, and computer evaluation diagnostics.
Debug builds also print these logs to the developer console. In the distributed
app, logs are not saved to disk, included
in backups, or sent automatically. You can view or clear them under Settings →
Logs. They are discarded when the app process ends. If you choose Share logs, the
system share sheet sends the displayed log text to the destination you select;
that destination's own privacy practices apply.

The developer does not receive or sell your learning progress. Computer evaluation
sends practice positions to the developer’s Stockfish service as described below. The app has no advertising,
analytics, tracking, or third-party SDKs. It does not request access to
contacts, location, microphone, camera, or photos.

## Computer evaluation

When a practice board is displayed or a move changes its position, the app can
send the position to the developer-operated service at
**stockfish.asgarovsoftware.com** over HTTPS for Stockfish analysis. The JSON
request contains the position in FEN notation and analysis settings. The
service receives your IP address and normal connection metadata. The request
includes an authentication key shared by the app and does not include your
saved progress, diagnostic logs, language preference, subscription status, name,
email, or a persistent app-generated identifier.

Successful evaluations are cached only in memory, with a limit of 200 positions.
The app uses an ephemeral network session without stored cookies, credential
storage, or a disk response cache. Session diagnostics include the service URL,
requested practice positions and analysis settings, request identifiers, elapsed
time, HTTP status, response previews, and network or decoding errors. Diagnostic
messages are limited to 4,096 characters and redact the configured authentication
key. These logs stay on your device unless you choose to share them. Changing positions or leaving
the board cancels pending work. Evaluation requires internet access and is
informational. Exercises can be completed without it.

## Subscriptions and Apple

Optional auto-renewable monthly, quarterly (three-month), and yearly subscriptions
are sold and managed by Apple through the App Store and StoreKit. Apple processes
your purchase and payment information under its own privacy policy. The developer
does not receive your payment-card details.

The app requests subscription products and prices from Apple and reads verified
StoreKit transactions to determine whether Premium access is active. StoreKit
may cache transaction information on your device. The app does not send your
transaction identifiers, receipts, subscription status, or learning progress to
a developer-operated server, and does not store a separate purchase history.
An internet connection may be needed to load plans, buy or restore purchases,
and update subscription status. Restore purchases contacts Apple only when you
choose that action. Manage subscription opens Apple's subscription settings.

## Email feedback

Submit feedback in the app’s About screen opens a draft addressed to
**office@asgarovsoftware.com** in your email app. The draft includes the app name,
version, and build number. No diagnostic logs, saved progress, subscription data,
device identifiers, or attachments are added automatically. You can edit or
cancel the draft; opening it does not send an email. If an email app is unavailable,
you can choose to copy the support address to your device’s clipboard.

If you send feedback, the developer receives your email address, your message,
and anything you choose to include, and uses them to respond and investigate the
feedback. Your email provider’s privacy practices also apply. You can request
deletion of feedback correspondence by contacting the address above.

## Device backups and external links

Locally saved progress, the language preference, and the developer override setting may be included in
device backups according to your Apple settings. Apple operates those services
under its own privacy policy. The developer
cannot access your backups. Opening the privacy-policy link uses your browser and
visits GitHub, whose own privacy policy applies to that visit. Opening Terms of
Use visits Apple; Apple’s privacy practices apply there.

The “See our other apps” page displays a bundled catalog and artwork without
network requests. Choosing an app opens its App Store page; Apple’s privacy
practices apply to that visit. No learning progress or diagnostic logs are sent
with these links.

## Your choices

Free lessons are available without an internet connection. Premium lessons are
available while StoreKit confirms an active entitlement, including cached access
when available offline, or while the local developer override is enabled. You
can disable the override by holding the journey’s knight for three seconds and
choosing Disable premium mode. You can restore purchases or manage/cancel a
subscription from the Premium screen. Deleting the app does not cancel an Apple
subscription.

Subscription expiry does not erase your completed-principle progress. Deleting the
app removes its local progress and language preference, subject to your device and backup settings. There
is no developer-held app account or learning-progress dataset to delete or export.
Feedback emails you choose to send are handled as described above.

## Children

No account, advertising or analytics is provided for any user, including children.
Computer-evaluation requests use the same Stockfish service described above.

## Changes and contact

This policy will be updated if the app's data handling changes.
For questions, contact **office@asgarovsoftware.com**.
