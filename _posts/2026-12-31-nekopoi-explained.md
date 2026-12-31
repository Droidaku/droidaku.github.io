---
title: "Nekopoi Explained: APK Risks, Blocks and Safer Choices"
description: "What Nekopoi is, why its site keeps moving, what an unofficial Nekopoi APK can do to your phone, and how to remove one properly. For adult readers."
category: apk
order: 4
image:
  path: /assets/img/nekopoi-explained.webp
  width: 1200
  height: 630
  alt: "Phone with a warning triangle and permission switches beside a shield"
---
Nekopoi is an Indonesian-language website and Android app known mainly for adult anime. It isn't in the Google Play Store, its web address changes often, and many of the files that carry its name come from people who have nothing to do with it. That combination makes it one of the riskier names to type into a search box.

This page is for adults who want to understand what the app is before they touch it, and for anyone who found it on a phone they look after. We don't link to the site or host the file, and there is nothing explicit here.

Last checked: 31 December 2026.

## What Nekopoi is

The name covers two things. One is a website that offers adult animation with Indonesian subtitles. The other is an Android app, shared as an APK file, that shows similar material. An [Indonesian explainer from March 2026](https://www.romisaputra.com/2026/03/apa-itu-aplikasi-nekopoi-inilah-penjelasan-lengkapnya.html) describes it as a free streaming and download service with a strong focus on adult anime, installed by hand because it isn't sold through Google Play.

It is easy to mistake it for a general anime app. Download pages often describe it with mild phrases like "watch anime offline" and use ordinary cartoon artwork, without saying plainly what the content is. If you were looking for regular series such as One Piece or Frieren, this is the wrong app, and the last part of this guide points to better ones.

## Why it isn't on Google Play

Google Play doesn't allow apps whose purpose is sexual content. That rule covers drawn and animated material as well as photographs, so an app like this can't be listed however well it is made.

This has a consequence people overlook. Apps on Google Play are tied to a developer account, scanned before release and scanned again later. They can be removed from every phone if something bad turns up. An APK from a random page has none of that. No one is responsible for it, and nobody will warn you if version 2.6 turns out to be harmful.

## Why the address keeps changing

Indonesia orders internet providers to block sites with pornographic content. Its communications ministry, now called Komdigi and formerly Kominfo, maintains that block list. When an address is blocked, a site in this position usually moves to a new one.

Every move creates an opening for impostors. Users search for the new address, and whoever has built a convincing page with the right words can be there first. After a few years of this, a search for the name returns a mixture of old addresses, copies, fan pages and traps, with no reliable way to tell them apart. There is no verified company page or registered developer to check against.

One download page under the Nekopoi name was reviewed by [MalwareTips' site scanner](https://tools.malwaretips.com/url-scan/nekopoi.pk), which rated it suspicious. The reasons given were ordinary ones: a landing page built to push a single file, no official developer credentials, and a route that avoids app store checks. That doesn't prove the file is malware. It shows how little there is to go on.

## What a bad APK can actually do

The word "malware" is vague, so it helps to know what happens in practice. The danger from fake adult apps is well documented. In 2026 the Indian government [warned about fake adult apps](https://www.newsbytesapp.com/news/science/indian-government-warns-of-fake-adult-apps-distributing-apk-files/tldr) promoted through social media that install hidden malware and ask for accessibility permission, which gives an attacker control of the phone.

That permission is the key to most serious cases. Accessibility access exists so that screen readers can describe the display and press buttons for people who need it. In the wrong hands it can read your messages, see a one-time code from your bank as it arrives, and approve a transfer while the screen looks idle.

Lesser problems are more common. An app may cover other apps with adverts, open web pages by itself, sign you up to a paid SMS service, or run something heavy in the background that empties the battery. Some of these apps hide their icon after installation so that you can't find them to uninstall.

There is also a risk that has no technical side at all. Fake adult apps and sites sometimes collect contact lists or photos and then threaten to tell people what you were watching. The embarrassment is what makes it work.

## Warning signs before you install

You can rule out a lot of files without opening them.

The page describes the app in general terms and never mentions that the content is adult. An honest page has no reason to hide it.

The file is far too small. A video app with its own player is usually tens of megabytes. A file of one or two megabytes is often just a shell that downloads something else later.

Several "download" buttons sit on one page and lead to different places. Only one can be the file, and the others are adverts.

The instructions tell you to switch off Play Protect. No legitimate app needs that. The same goes for a page that tells you to ignore a warning because it is "a false positive".

The version number doesn't agree with other pages. When three sites offer three different "latest" versions, nobody knows which one is original, and that includes the people uploading them.

If you still want to examine a file, our [APK checking guide]({{ '/how-to-check-an-apk-file-before-installing/' | relative_url }}) explains hashes, signatures and permissions. Be aware of its limit in this case. The strongest check compares the signing certificate with a trusted copy, and for Nekopoi no trusted copy exists. You can find out what permissions a file wants, but you can't find out whether it's genuine.

## Permissions that don't belong in a video app

After installation, open Settings, then Apps, choose the app and look at Permissions.

| Permission | Does a video app need it? |
|---|---|
| Internet access | Yes |
| Notifications | Optional |
| Storage or media | Only to save downloads |
| SMS | No |
| Contacts | No |
| Phone and call logs | No |
| Location | No |
| Accessibility service | No |
| Device admin | No |
| Display over other apps | Rarely, for a floating player |

A single "No" from that table is enough to remove the app. You don't need to work out what it was planning.

## How to remove it completely

Uninstalling is normally simple. Bad apps try to make it difficult, so do these steps in order.

<figure><img src="{{ '/assets/img/nekopoi-explained-diagram.webp' | relative_url }}" width="1200" height="750" loading="lazy" decoding="async" alt="Four steps to remove a doubtful Android app: airplane mode, access off, uninstall, scan"><figcaption>Follow the order, because a bad app can block its own removal.</figcaption></figure>

Turn on airplane mode first. It stops the app from sending anything while you work.

Open Settings and search for "Accessibility". Look through the installed services and switch off anything you don't recognise. Then search for "Device admin apps" and do the same there. An app with admin rights can block its own removal, and once those rights are gone the uninstall button works again.

Search for "Display over other apps" and "Install unknown apps", and remove the permission from the app and from the browser you used to download it.

Now go to Settings, then Apps, and open the full list, including apps without an icon. Sort by install date if your phone allows it. Uninstall the app and anything else that arrived on the same day that you didn't choose.

If the button is greyed out or the app reappears, restart in safe mode. On many phones you hold the power button, then press and hold "Power off" until the option appears. Safe mode runs only the apps that came with the phone, so the unwanted one can't defend itself.

Delete the APK file from your Downloads folder too. Then turn airplane mode off, open the Play Store, tap your profile picture, choose Play Protect and run a scan.

## If you entered details or gave it wide access

Use a different, clean device for this part. Change your email password first, because email can reset everything else. After that, change your bank login and any account that shares a password with it.

Call your bank if you use its app on the same phone and the suspicious app had SMS or accessibility access. Tell them your phone may have been compromised. They can watch the account or block transfers for a while. You don't have to explain which app it was.

Check your mobile balance and subscriptions for services you didn't order. Your operator can cancel them and often block paid SMS altogether.

If the phone still behaves strangely, back up your photos and do a factory reset. Don't restore apps from a backup automatically, since that can bring the problem straight back. Install them again one by one from Google Play.

## If someone is threatening you

Messages that say "we recorded you" or "we will send this to your contacts" are a known form of blackmail. Most are sent in bulk to thousands of people and are bluffs, even when they include an old password of yours that leaked somewhere else.

Don't pay. Paying shows that you can be pressured, and the demands usually continue. Don't argue with the sender either. Take screenshots, block the account, report it to the platform, and contact the police or your country's cybercrime unit if the threats go on.

If you are under 18, or the person being threatened is, tell an adult you trust straight away. You aren't in trouble, and people who deal with this every day can help. Services such as Take It Down can help stop images of minors from being shared.

## If you found it on a child's phone

Stay calm. Many children land on adult material by accident, and pages that describe this app as a normal anime player make that more likely.

Ask how it got there before you decide what it means. Then remove it using the steps above, because the security problem is real whatever the reason.

To prevent a repeat, set up Google Family Link, which can require your approval for app installs and block installs from unknown sources. In the Play Store settings, turn on parental controls with an age rating. SafeSearch in Google and a family-safe DNS service on your home router will filter a great deal more. None of these is perfect. Talking about what they might run into works better than any filter alone.

## Is it illegal to use?

It depends on where you are, and we aren't lawyers. Two separate questions are involved.

The first is adult content. Indonesia has a strict pornography law, and several other countries restrict access or distribution too. Elsewhere it is legal for adults. Drawn material that depicts minors in a sexual way is illegal in many countries, whatever the art style, and it should be avoided and reported everywhere.

The second is copyright. A site that offers studio work for free without a licence is infringing the rights of the people who made it, whatever the genre. For adult animation, licensed shops and services exist. They verify age, pay the creators, and don't need you to install an unknown file.

## Does a VPN make it safe?

A VPN hides which site you visit from your internet provider. It does nothing about the file you download. A harmful APK works just as well through an encrypted tunnel.

Free VPN apps add a risk of their own, since the operator can see which sites you connect to, and running a service costs money that has to come from somewhere. Bypassing a government block may also be an offence where you live. If your worry is the safety of the phone, a VPN is an answer to a different question.

## If you were looking for ordinary anime

A large share of people who search this name want subtitled anime for nothing. That exists, legally, and Southeast Asia is one of the best places in the world for it.

Muse Indonesia, Muse Asia and Ani-One Asia are official YouTube channels run by licensed distributors. They publish full episodes, including shows from the current season, and some come with Indonesian subtitles. Bilibili also has a licensed catalogue in the region, part of it free with adverts. Nothing has to be installed beyond apps you probably have already.

We compare these and others in our guide to [free anime apps by country]({{ '/free-anime-apps-legal-by-country/' | relative_url }}). If you prefer to pay for a bigger library, [our main comparison]({{ '/best-anime-apps-by-what-you-watch/' | relative_url }}) covers Crunchyroll, Netflix and HIDIVE.

## Our view

We wouldn't install it. That has little to do with taste. No verified source exists, so you can never know whose file you have, and the category is one that criminals already use as bait. An adult who wants this kind of material has licensed options that don't ask for control of a phone that also holds a banking app.

If it's already on your device, check accessibility and device admin access today, then remove it. The whole job takes about ten minutes.

## Safer browsing if you choose adult sites anyway

Adults make their own decisions, and some readers will continue to visit sites in this category. A few habits limit the damage.

Stay in the browser and install nothing. A modern browser keeps a web page inside a box with little access to the rest of the phone. An installed app starts with more freedom and can ask for much more. Most of the serious cases described above need an installation, so refusing one removes most of the danger.

Keep the browser and Android itself up to date. Security updates close the holes that would let a page escape from that box. If your phone no longer receives updates, use it for less sensitive things and keep banking on another device.

Block pop-ups and notifications in the browser settings. When a page asks for permission to send notifications, refuse. That one button causes months of fake virus warnings.

Don't register. If a site insists on an account, it's collecting data that could leak later with your email address attached. Leaks of adult site databases have happened several times, and they feed the blackmail messages covered earlier.

Never pay with a debit card on a site you can't identify. Licensed services accept normal payment methods, show a company name on the receipt, and let you cancel.

## Shared phones and work phones

Many families share one phone, and many people read private messages on a device that belongs to an employer. Both situations change the risk.

On a shared phone, an unknown app reaches everybody's data. Your sister's photos, your father's bank messages and the school's group chat are all on the same device. The person who installs the app accepts a risk for people who were never asked. Android lets you create separate user profiles on many phones, which keeps files and apps apart. That is good practice for any shared device.

On a work phone, the employer may see the list of installed apps through its management software. Installing unknown software often breaks the company's rules, whatever the app is for. If it does harm, the consequences go beyond your own accounts. Keep it off work devices entirely, and if something is already there, tell the IT department early. They'd much rather hear it from you than discover it.

## Why so many websites recommend it

You may have seen pages that praise the app, list its "features" and give it 4.8 stars. It helps to know how such pages are made.

A search term with many visitors attracts people who earn money from adverts and downloads. They write a page around the term, often without opening the app. That's why the texts resemble each other, why the feature lists are the same, and why the version numbers don't match. The star rating isn't a survey. It's a number someone typed into the page.

There's a simple test for any download article. Look for one sentence that says something against the app. A writer who has really examined it will have found at least one fault. If everything is perfect, safe and free, you're reading an advert.

Look for a date and a named author too, and see whether the page says how it reached its conclusions. We've tried to do that at the bottom of ours, including what we didn't check.

## What to tell a friend who has it installed

If you notice the app on a friend's phone, the subject is awkward, and most people say nothing. The security side gives you an easy way in.

You could say that you read about apps from outside the Play Store that take over accessibility settings, and ask whether they've checked theirs. That's true, it's useful, and it doesn't pass judgement on anyone's taste. Show them where the setting is. Most people have never opened that menu and are surprised by what they find.

If they've already lost money, help them call the bank straight away. The first hours matter most, since some transfers can still be stopped. Shame makes people wait, and waiting is exactly what the thief needs.

## How this guide was put together

We used public reports and general Android documentation. We didn't install the app or visit the site, so we make no claim about what any particular version contains. Where a source only shows suspicion, we have said so. Corrections are welcome [on GitHub](https://github.com/Droidaku/droidaku.github.io/issues).
