---
title: "How to Check an APK File Before You Install It"
description: "Check an APK's hash, signing certificate, package name and permissions before installing it, with the exact commands for Windows, Mac, Linux and Android."
category: apk
order: 1
image:
  path: /assets/img/how-to-check-an-apk-file-before-installing.webp
  width: 1200
  height: 630
  alt: "Magnifying glass showing a fingerprint beside a sealed package with a tick"
---
An APK file can carry the right icon, the right name and the right version number and still be a different app from the one you wanted. All three are plain data that anyone can copy. What nobody can copy is the developer's private signing key, and that makes an APK much easier to check than most people assume.

This guide goes from a ten second check to a proper inspection. You can stop at whichever level suits the app. A wallpaper app needs less scrutiny than anything that will hold your messages or your bank login.

## What is inside the file

An APK is a ZIP archive with a different extension. Rename a copy to `.zip` and you can open it on a computer. Inside you will usually find `AndroidManifest.xml`, which declares the package name, permissions and components, one or more `classes.dex` files holding the compiled code, a `lib` folder with native libraries for each processor type, and the images and layouts the app draws on screen.

The manifest is stored in a binary format, so opening it in a text editor gives you nonsense. You need a tool to read it, and we get to one below.

Since the archive can be unpacked, changed and packed again, the contents alone prove nothing about who made it. That job belongs to the signature.

## Start with the package name

Every Android app has a package name such as `org.mozilla.firefox`. It is the app's real identity on your phone. Two apps can both be called "Firefox", but a phone can only hold one app with that package name per user profile.

<figure><img src="{{ '/assets/img/how-to-check-an-apk-file-before-installing-diagram.webp' | relative_url }}" width="1200" height="750" loading="lazy" decoding="async" alt="Four APK checks: package name, SHA-256 hash, signing certificate and permissions, with what each one tells you"><figcaption>Four checks, from quickest to most thorough.</figcaption></figure>

If the app is on Google Play, open its page in a browser and look at the address. The part after `id=` is the package name. Compare it character by character with the one in your file. Lookalikes tend to rely on small edits, such as an extra letter, a swapped word, or `.pro` added at the end.

A matching package name is a good sign and nothing more, because a repackaged app can keep the original name. A name that doesn't match is a clear reason to stop.

## Compare the hash when the source publishes one

A hash is a short fingerprint calculated from the whole file. Change one byte and the result is completely different. If the developer lists a SHA-256 hash next to the download, calculate it on your copy and compare.

On Windows, open PowerShell in the download folder:

```powershell
Get-FileHash .\app.apk -Algorithm SHA256
```

On a Mac:

```bash
shasum -a 256 app.apk
```

On Linux, or in a terminal app on Android:

```bash
sha256sum app.apk
```

Upper and lower case don't matter. Every other character does.

Think about where the published hash came from. If it sits on the same page as the download, it proves the file arrived intact, but anyone who controls that page could have changed both. The check is worth far more when the hash comes from somewhere separate, such as the developer's own GitHub release.

You will still see MD5 hashes on many download pages. MD5 catches a broken download perfectly well. It isn't suitable for proving a file is genuine, because researchers have long been able to build two different files that share one MD5 value. Use SHA-256 when you have the choice.

## Check who signed it

This is the check that matters most. Android refuses to install an unsigned APK, so every working file carries a certificate. The certificate itself is normally self-signed, which means it won't tell you a verified company name. What it gives you is continuity: the same developer uses the same key from one version to the next.

Google's `apksigner` tool, part of the Android SDK Build Tools, prints the details:

```bash
apksigner verify --print-certs app.apk
```

Look for the line that starts with `Signer #1 certificate SHA-256 digest`. Compare that value with one from a copy you already trust, such as an earlier version you got from the official source. Some developers, particularly of privacy and open source apps, publish their certificate fingerprint for exactly this purpose.

Don't confuse the two fingerprints. The file hash changes with every release. The certificate digest should normally stay the same for years.

There is one legitimate reason for a mismatch. An app can be signed with one key on Google Play and a different key on F-Droid or the developer's website. Both can be genuine, so compare like with like.

## Let your phone do the signature check for you

If you already have the official version installed, Android will run this comparison without any tools. An update only installs over an existing app when the signature matches. When it doesn't, you see a message along the lines of "App not installed as package conflicts with an existing package".

Plenty of tutorials tell you to uninstall the original and try again. Pause before you do that. The message means the new file was signed by somebody else. Uninstalling removes the app's private data as well as the one thing that was protecting you from the swap.

## Read the permissions against the job

The `aapt2` tool, also in the SDK Build Tools, reads the manifest without installing anything:

```bash
aapt2 dump badging app.apk
```

You will get the package name, version, minimum Android version and the full permission list. Ask whether each sensitive permission fits what the app is for.

| Permission | Reasonable for | Questionable for |
|---|---|---|
| `READ_SMS`, `RECEIVE_SMS` | A messaging app | A game or video player |
| `SYSTEM_ALERT_WINDOW` | Chat bubbles, screen filters | A simple offline tool |
| `REQUEST_INSTALL_PACKAGES` | A browser, file manager or app store | A photo editor |
| `BIND_ACCESSIBILITY_SERVICE` | A screen reader or automation tool | Almost everything else |

Accessibility access deserves the most care. It lets an app read what is on the screen and tap on your behalf, which is why banking trojans keep asking for it. If an app you just sideloaded sends you to the accessibility settings and you can't explain why, uninstall it.

## Scan it, and know what a clean scan means

VirusTotal runs a file past dozens of antivirus engines at once. Before uploading, search for the file's SHA-256 hash. If someone has already submitted the same file, you get the report without uploading anything. Files you do upload are shared with security companies, so never submit an APK that contains private work.

One or two obscure engines flagging a file, with vague names like "riskware", happens to harmless apps. Several well known engines agreeing on a named trojan family is a different matter.

A clean result means nobody recognises the file as bad yet. New malware gets clean results too, so treat a scan as one piece of evidence and keep the signature check.

## Watch for files that aren't really APKs

Many modern apps are delivered as several pieces called split APKs. Download sites bundle those into `.apks`, `.apkm` or `.xapk` files, which Android's built-in installer can't open directly. You need a separate installer app for them, and that adds one more piece of software to trust. When a normal single APK is offered, it is the simpler choice.

Be wary of a download that turns out to be a tiny "installer" which then fetches the real app. You can check the small file as carefully as you like, but it says nothing about what it downloads later.

## Install it with the door half closed

Since Android 8, permission to install apps is granted to each source separately. Your browser or file manager asks once and keeps that right until you remove it. After installing, open Settings, search for "Install unknown apps", and switch it off for that source again.

Leave Google Play Protect on. It scans sideloaded apps too. If it blocks a file outright, read the reason instead of hunting for the switch that turns it off.

On first launch, refuse any permission you can't explain. A well built app will ask again when you use the feature that needs it, and by then the reason is usually obvious.

## When the check fails

If the hash is wrong, download the file once more on a stable connection, since a cut-off download is the most common cause. If it's wrong a second time, delete it.

If the certificate doesn't match, don't install the file, however well everything else checks out. And if you have already installed something you now doubt, turn off its accessibility and device admin access first, because those can block removal. Then uninstall it, run a Play Protect scan, and change the passwords for any account you opened while it was on the phone. Use another device for the password changes.
