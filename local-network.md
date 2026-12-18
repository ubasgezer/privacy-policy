# Privacy Policy: On-device with optional local network access

**Effective date:** December 18, 2026

This policy applies to apps published by Ugur Basgezer ("the developer") whose store listing
links to this page ("the app"). In short: **the app does not collect, share or sell any personal
data. Nothing you add to it is sent to the developer or to any server on the internet.** If you
turn on the optional remote access, your content and settings can be viewed and changed from web
browsers on your own local network that you have paired with your PIN.

## Your content

- Content you add to the app, such as photos you pick, is stored in the app's private storage on
  your device. Other apps cannot access it.
- When you choose photos or files, the app uses Android's built-in picker and only receives the
  items you select. It does not ask for permission to read your whole photo library or storage.
  If the picker shows items from a cloud service (for example Google Photos), the picker, not the
  app, fetches them.
- Any processing of your content, such as reading the date a photo was taken, happens on your
  device only.
- Removing content in the app deletes the app's copy. Your originals are never changed or deleted.

## Settings

Your settings are stored on your device only.

## Remote access (optional, off by default)

You can turn on remote access in the app's settings to use the app from a web browser on another
device, such as a phone or computer, on the same local network (for example your home Wi-Fi).

- **Only while the app is open.** The app runs a small web server on your device only while
  remote access is on and the app is in the foreground. It stops when you leave the app.
- **Only your local network.** The server only accepts connections from local network addresses.
  It cannot be reached from the internet, and the app does not contact any internet service to
  provide this feature.
- **Only browsers you pair.** A browser has to enter the PIN you set in the app before it can do
  anything. A paired browser can do what the app's remote access offers, such as viewing, adding
  and removing your content in the app and changing its settings.
- **Not encrypted.** The connection uses plain HTTP, so other people on the same network could
  see what is sent, including the PIN while pairing and the content shown in the browser. Use
  remote access only on networks you trust.
- **What is stored on your device:** a salted hash of your PIN (not the PIN itself) and, for each
  paired browser, a hash of its sign-in token, the kind of browser and system it reported (for
  example "Chrome on Windows"), when it was paired and roughly when it was last used. This is
  shown in the app's settings so you can recognize and sign out browsers. Browsers that have not
  been used for a long time are signed out automatically. IP addresses are only kept in memory
  for a short time to limit PIN guessing and are never saved.
- **What is stored in the browser:** a sign-in token in the browser's local storage for the app's
  address on your network. It is only sent to the app on your device, never to any other site.
  No cookies are used.
- **Your network settings:** to show the address to open, the app reads your device's local
  network address. It does not read Wi-Fi network names or scan for other devices.

## Backups

The app opts out of Android's device backup. Your content and settings (including remote access
settings and paired browsers) are not included in your Google account backup.

## What the app does not do

- It does not send data to the developer or to any server on the internet. Its only network use
  is the optional remote access on your local network described above.
- It has no user accounts. The remote access PIN only pairs your own browsers with the app.
- It contains no advertising, analytics or crash-reporting tools.
- It does not access your location, contacts, camera or microphone.

## Deleting your data

All data lives on your device. You can remove content in the app, sign out paired browsers in the
app's settings, or delete everything by clearing the app's storage (Settings > Apps > the app >
Storage > Clear storage) or by uninstalling the app. Signing out a browser in the app makes its
sign-in token useless; to remove the token itself, clear that browser's site data.

## Children

The app is not directed at children and does not knowingly collect information from anyone,
including children.

## Changes to this policy

If this policy changes, the updated version will be published at this address with a new effective
date.

## Contact

Questions about this policy: privacy-policy@basgezer.com
