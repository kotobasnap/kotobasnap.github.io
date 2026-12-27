---
layout: default
title: Privacy Policy
lang: en
description: How Kotoba Snap handles your information.
---

<p class="langswitch"><a href="/privacy/">简体中文</a></p>

**Effective date: 2026-07-28**
**Last updated: 2026-12-26**

Kotoba Snap ("the app") is a Japanese vocabulary learning tool: you photograph or pick an image, the app recognizes the Japanese text in it, and helps you turn unfamiliar words into flashcards you can review.

This policy explains how the app handles your information. **The app has no accounts — you do not register or sign in, and every feature works without doing so.**

## 1. What the developers never receive

We (the developers of this app) **operate no server**, and therefore **never receive or store** any of the following:

- The images you photograph or select
- The text recognized in those images
- The flashcards, notes, and review history you create
- Your name, email address, phone number, location, or any account information

**Unless you have turned the AI features on yourself**, the app's own code never transmits any of it anywhere. Once they are on, each time you tap AI translation, "Re-split with AI" or "AI analysis", the text that goes with it is sent to **the provider you chose**. When you tap "AI scan", **that one photo** is sent to that provider. None of this goes through us, and none of it is visible to us (section 3.3).

That is not the same as "nothing ever leaves your device". The paths that do are: **your phone's own operating-system backup** (section 2), **diagnostic data sent by the Google ML Kit SDK this app integrates** (section 4), **the AI features if you turn them on** (section 3.3), and **the request a site receives when you open a web page inside the app** (section 3.4). Please read all of them.

## 2. Where your data lives

All of the following is stored in the app's **private storage area on your device**:

- **A copy of your source images.** Images you photograph or select are copied into the app's private directory so you can later see where a flashcard came from. This copy is **not in your system photo library** and is not accessible to other apps.
- **The text of each source**: the text recognized in an image, and **text you pasted in**. It is kept so you can open a source again and re-read it, and so a card can be traced back to the sentence it came from. If you used "AI scan" or "Re-split with AI", the words the AI split the text into are kept with the photo's text.
- **Flashcard data**: written form, reading, part of speech, meanings, your own notes, JLPT level, and the link to the source image.
- **Review history**: when you reviewed a card, and whether you chose "Known" or "Unknown".
- **AI translations** (only if you have turned on and used AI translation): the original sentence, its translation, and which provider and model produced it. They are kept so that seeing the same sentence again does not send it, or bill you, a second time. Sentences translated from a photo you never made a card from are kept too.
- **App settings** and usage counters.
- **A dictionary index** built locally from the dictionary data bundled with the app. It contains none of your input.

You can cap how much space source images may use, or clear all source images at once, from Settings. Deleting a flashcard also deletes its review history. Saved AI translations can be cleared all at once under Settings → AI features; at most 5,000 sentences are kept, and the oldest go first.

Source text is a separate matter, and we state it plainly rather than imply otherwise: **this version provides no way to delete one source's text from inside the app**, and clearing source images does not remove it. (Once every card made from a source is deleted, the source goes with them, along with the AI translations of its sentences.) Uninstalling the app removes it with everything else (section 7).

### Operating-system backup and moving to a new phone

**This app provides no cloud sync operated by us**, and never sends your images, flashcards, or review data to our servers.

However, **your phone's own operating-system backup may back up and restore some of this app's data**, depending on your system settings. In the current version:

| | iPhone (iCloud Backup) | Android (Google Auto Backup) |
|---|---|---|
| Flashcards, review history, source text, settings | Included in system backup by default | Included in system backup by default |
| Source image copies | **Explicitly excluded** from backup | **Explicitly excluded** from backup |

"Included by default" describes the platform's default behaviour. Whether a backup actually exists, and whether it can be restored, depends on whether you have system backup enabled and whether it completed successfully.

**Source image copies are explicitly excluded on both platforms**, to keep fewer copies of your photos in the cloud or in transit. On Android this exclusion applies to cloud backup, to direct device-to-device transfer when setting up a new phone, and to transfers to a non-Android device.

So after moving to a new phone: **your flashcards and review history come back; the source images do not.** The groups under Source on the cards tab are still there and still work — their covers simply show text instead of the photo.

These backups live in **your own Apple or Google account**, which we cannot access. Whether backup is on, and how to delete an existing backup, is governed by your system settings and Apple's or Google's policies.

**Uninstalling the app deletes all local data on that device.** If your system has already made a backup, what happens to that copy is determined by those platform backup settings, not by us.

## 3. Text recognition happens on your device

Text recognition (OCR) runs **locally on your device**:

- On Android, via Google ML Kit's on-device text recognition.
- On iOS, primarily via Apple's VisionKit, with Google ML Kit as a fallback.

**When a photo is recognized on your phone, neither the image nor its text is sent to us, or to Google.** ("AI scan" is a different thing: it sends the photo to the provider you chose — see 3.3.) On the latter, Google states in the [ML Kit Terms of Service](https://developers.google.com/ml-kit/terms) that when you use ML Kit APIs, processing of the input data (images, video, text) fully happens on-device, and ML Kit does not send that data or the resulting outputs to Google servers. Apple's VisionKit is a built-in on-device system capability and likewise recognizes text locally.

Dictionary lookup and review are likewise entirely local — the dictionary ships with the app and needs no network connection. **The default Japanese word segmentation is on-device too** (Kuromoji on Android, the system tokenizer on iOS).

Segmentation has a second path, though: on the Reading tab you can press "AI split" (Re-split with AI), and that one **does use the network** — it goes through section 3.3 (which you must turn on and give a key). Long-pressing a word and choosing "AI analysis" does the same. Neither happens unless you press it.

### 3.1 Reference translation is also on-device, but its language pack is downloaded

The app can show a sentence-by-sentence **reference translation** (Japanese → English or Simplified Chinese, whichever matches your interface language) of the recognized text. Translation also runs **locally on your device**:

- On iOS 18 and later, via Apple's built-in system translation. The feature is not offered below iOS 18.
- On Android, via Google ML Kit's on-device translation.

**Neither your images nor the recognized text are sent anywhere to produce a *reference translation*** — not to us, not to Google or Apple. (AI translation is a different thing and does send them; it is off by default — see 3.3.)

**One part does use the network, and we state it separately: the translation language pack does not ship with the app and has to be downloaded the first time you use the feature.** That is a real network request, it happens only after you tap to start it, and what is downloaded is a general-purpose language model — **the request carries none of your images or text**. Once downloaded the pack stays on your device and translation needs no network afterwards.

On Android that download is performed by Google's ML Kit; on iOS it is performed by the system and follows your own cellular-data settings.

### 3.2 What needs the network, and what does not

In one sentence: **by default, apart from downloading a language pack the first time you use Reference Translation, nothing in this app needs a network connection.** The exceptions all start with you: turning on the **AI features** and entering your own API key (off by default, section 3.3 — AI scan, AI translation, re-splitting with AI, and AI analysis), and opening a web page inside the app (section 3.4).

| Feature | Needs network? |
|---|---|
| Taking a photo / picking from the library | **No** |
| Pasting text in from the clipboard | **No** |
| Text recognition ("Scan on phone") | **No** |
| Furigana | **No** |
| Dictionary lookup, candidates, glosses | **No** (the dictionary ships with the app) |
| Grammar lookup (sentence patterns) | **No** (the grammar data ships with the app) |
| Creating, editing, searching and organising cards | **No** |
| Review | **No** |
| Revisiting a source and its text (recognized or pasted) | **No** |
| **Reference translation** — first use | **Yes**: downloads a language pack, once |
| **Reference translation** — after the pack is downloaded | **No** |
| **AI scan** (off by default; you must turn it on and add your own key) | **Yes**: sends that one photo to the provider you chose |
| **AI translation** (same switch, off by default) | **Yes**: each translation sends the recognized text to the provider you chose |
| **Re-split with AI** (same switch, off by default) | **Yes**: sends that passage of text to the provider you chose |
| **AI analysis** (same switch, off by default) | **Yes**: sends the word **together with the sentence it appears in** to the provider you chose |
| **Opening a web page inside the app** (only when you type an address) | **Yes**: it requests the page from the site you asked for, like any browser |

In other words: **once the pack has been downloaded, and as long as you do not turn the AI features on or open a web page, taking photos, recognition, dictionary lookup, review, furigana and card editing all work in airplane mode.** (The privacy-policy link under Settings → About opens a web page in your browser, which naturally needs the network; it does not handle any of your data.)

### 3.3 AI features (optional, off by default)

These features are off by default. Turning them on takes two deliberate steps: switching it on in settings and choosing a provider, then entering **an API key you obtained yourself from a provider**. Since version 1.6.0, if you have not set them up yet, the page where you check a photo, the recognition result and the page shown when the phone found no text also have an "AI scan" (or "AI rescan") button: at that point it opens the setup and **sends no photo**. Other than that, while the switch is off these features have no entry point in the app. Until a key is entered, they make no network requests of any kind; when you enter one during setup and tap "Check and continue", the app sends the provider one fixed sample sentence to confirm the key works, which contains nothing of yours.

Once it is on there are **four** entry points that use the network, and each one only fires when **you tap** it:

| Entry point | Where it is | What is sent |
|---|---|---|
| **AI scan** (since version 1.6.0) | the page where you check a photo; "AI rescan" on the recognition result; the page shown when the phone found no text | **that one photo**, as you cropped it |
| **AI translation** | the Translation tab, on the recognition result and on a text you open again from the camera or cards tab | the recognized text |
| **Re-split with AI** | the same two places, "AI split" at the top right of the Reading tab | the text of that page |
| **AI analysis** | the menu you get by long-pressing a word | that word, **and the sentence it appears in** |

All four share one switch and one key. Everything below holds for all four:

- **Nothing goes automatically.** It goes only when you tap. After a failure nothing is sent again by itself; sending again takes another tap.
- **A photo is sent only when you tap "AI scan" or "AI rescan", and only that one photo.** What is sent is a newly made copy of the cropped picture, without attached details such as where or when it was taken or the camera model. Faces, names and addresses visible in the picture do go with it; you can crop them out first. The other three entry points send text only. If you do not want this, turn off "Scan photos with AI" under Settings → AI features and the button is gone.
- **You can cancel after sending**, but the provider may already have the photo and may still bill for it.
- **The key is kept only in this device's secure storage** (iOS Keychain / Android Keystore). It is not included in backups and does not move to a new phone — after switching devices you will need to enter it again. The app never sends the key to us (we have no server), and never writes it to logs, crash reports, or export files.
- **Translations are kept on this device** and shown again without being sent a second time (since version 1.6.0; earlier versions dropped them when the app closed). The text and words from "AI scan" are kept once you save a card from that photo, just like text recognized on the phone; results of "AI analysis" are not kept. Section 2 says how to clear them.
- **Usage is billed to your own account with that provider.** We do not handle, take a share of, or see your usage.

**Whichever provider you choose is where your text and photos go, under that provider's own terms.** The providers currently available, and what matters about each:

| Provider | What matters |
|---|---|
| Claude (Anthropic) | Its commercial terms state that customer content is not used to train models |
| ChatGPT (OpenAI) | API data is not used for training by default; abuse-monitoring logs are retained for up to 30 days |
| DeepSeek | **Data is processed and stored in mainland China, and this provider uses submitted content, photos included, for model training by default** — turning that off is something you do on their own site |

The app shows an explanation and asks for your agreement before the first time it sends text to a given provider, and **asks separately about photos**: agreeing to one is not agreeing to the other. It **asks again if you switch providers**, because who receives your content has changed.

We make no representations about how these providers handle your data — that is a relationship between you and them. The table reflects each provider's published terms as of 2026-08-08; where it differs from a provider's current terms, theirs govern.

One more thing needs stating separately because it is not tied to any feature: the Google ML Kit SDK integrated in this app automatically sends limited diagnostic data (see section 4). It is not triggered by any particular feature, and it does **not** include your images or text.

### 3.4 Opening a web page inside the app

The camera tab has a "Web" button at the bottom: you type an address, the app opens that page inside itself, adds furigana to the Japanese on it, and can take the text on the page — what is on screen, the whole page, or just what you selected — into the recognition result screen to look words up and make cards from them.

- **This is real browsing.** The site you open receives your request exactly as it would from any browser — including your IP address, and whatever cookies it sets. That is not something this app adds; it is what opening a web page is.
- **Nothing reaches us.** We have no server. The addresses you visit are not sent to us, and not to anyone other than the site itself.
- **The page's own scripts, ads and trackers run as usual**, just as they would if you opened the same page in your system browser. We can neither see nor block them, and we make no promises about them.
- **Furigana is produced on your device.** The text on the page is not sent anywhere in order to annotate it.
- **The app keeps the addresses you have entered, at most 10 of them, on this device, to offer as "recently visited" on the start screen; there are no bookmarks.** (Since 2026-12-18. Earlier versions kept no browsing history at all.) Those 10 live in the same local database as your other settings, are not sent to us or to anyone, and are deleted when you uninstall the app (section 7). **Only addresses you typed, or picked from that list, are recorded** — pages you reached by tapping a link are not. This version has no in-app way to clear the list and no setting for the number kept.
- **Back and forward within a page are handled by the web view component itself**; its cookies and cache live in that component's own storage on this device.
- **The one path between them runs in a single direction, and you press it.** The browser cannot read your cards, your source images or your existing recognition results, and none of them change because of what you browsed. The other way round: when you press "send what is on screen" or "send the whole page", or select text and press "send the selection", **that text is handed to the recognition result screen**; if you then save a card there, the text is kept on this device as a source text, exactly like text you pasted in (section 2). Press nothing and nothing is kept. All of this happens on the device, with no network.

In one sentence: **the browser itself sends none of your in-app data anywhere; but it lets you go to any site, and the site you go to knows you were there.** What it leaves on this device is the at-most-10 addresses you entered, plus whatever you chose to save after sending text to the reading flow.

## 4. Diagnostic data collected by a third-party SDK

**The app does use the network, and we cannot claim that no data ever leaves your device.**

The Google ML Kit SDK integrated in this app automatically sends limited diagnostic and usage metrics to Google. **This version provides no in-app setting to turn that SDK telemetry off.**

Per Google's official data disclosures ([Android](https://developers.google.com/ml-kit/android-data-disclosure) / [iOS](https://developers.google.com/ml-kit/ios-data-disclosure)), that information includes:

**Common to both platforms**

- Device information (manufacturer, model, OS version and build)
- App package name / bundle ID and version
- Per-installation identifiers, which Google states are **not** intended to uniquely identify a user or physical device
- Performance metrics (such as latency)
- API configuration (such as image format and resolution)
- Event type and error codes

**Android only, in addition**

- Input/output sizes and feature version

Google states that this data is transmitted over HTTPS and is not shared with third parties. **These diagnostic metrics do not include your images or the recognized text** — as described in section 3, Google states this explicitly in the ML Kit Terms of Service.

For how Google handles this data, see [Google ML Kit Terms & Privacy](https://developers.google.com/ml-kit/terms) and the [Google Privacy Policy](https://policies.google.com/privacy).

Beyond the ML Kit diagnostic and usage metrics described above, the app contains **no** advertising SDK, no general-purpose behavioural analytics SDK, and no crash-reporting SDK.

## 5. Permissions

| Permission | Why |
|---|---|
| Camera | Used only when you choose "Take photo", to capture the image to be recognized |
| Photos / Photo library | Used only when you tap "Photos". The app receives only the single image you selected; it does not read your library as a whole |

The app reads your **clipboard** only at the moment you tap Paste on the camera tab, and only to take the text you meant to paste. It never reads the clipboard in the background, and the text goes nowhere off the device — see section 2 for where it is stored. On iOS the system itself asks you to allow each paste; if you decline, the app receives nothing, and it cannot tell a refusal apart from an empty clipboard, so it does not claim to know which happened.

The app requests no location, contacts, microphone, phone, or SMS permissions.

On Android this app declares no permissions of its own. The app info page may show `INTERNET` and `ACCESS_NETWORK_STATE`; those come from the Google ML Kit components described in section 4.

## 6. Children

The app is not directed at children under 13. It has no accounts and **asks for no name, email address, date of birth, or any other identifying information**.

Where images and flashcards are stored, and how operating-system backup treats them, is described in section 2; the Google ML Kit diagnostic data is described in section 4. These apply the same way to everyone, including children.

## 7. Your rights

**We hold none of your content on any server of ours**, so your control over that content is entirely on your device:

- **Access**: every flashcard and source image is viewable in the app.
- **Deletion**: delete individual flashcards, clear all source images, clear saved AI translations, or uninstall the app to remove all local data on that device. **The text of a source — recognized or pasted — cannot be deleted on its own in this version**; uninstalling removes it.
- **Export**: not available in this version.

Two things we cannot do on your behalf:

- The copy held in an **operating-system backup** — manage it in your iCloud or Google account backup settings (section 2).
- The **diagnostic data Google ML Kit has received** is held by Google; see the Google privacy links in section 4. We neither hold it nor can delete it for you, so we will not promise you a deletion channel we cannot honour.

If you have questions about how the app handles data, or want help understanding any of the above, contact us at the address below.

## 8. Changes to this policy

If this policy changes, we will update the "Last updated" date at the top of this page. Where required by law or otherwise appropriate, we will provide additional notice.

## 9. Contact us

**kotobasnap.support@gmail.com**

We will do our best to respond within a reasonable time.
