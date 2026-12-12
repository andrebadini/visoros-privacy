# VisorOS Privacy Policy

Last updated: December 12, 2026

VisorOS ("the app") is an Android app that connects your phone to Even Realities G2 smart glasses and shows your phone's information on them. It is developed by **André Badini** ("we") and is **not an official Even Realities product**.

Privacy contact: **andrebadini@gmail.com**

## 1. Summary

- **VisorOS has no server of its own, no user accounts, no ads and no analytics of its own.** We do not sell or receive your data.
- Most of the work happens **on the phone**: speech recognition, reading notifications, calendar, contacts, documents, on-device translation, on-device AI (Gemma and Gemini Nano) and "Phone screen".
- Some features only work by talking to **third-party services over the internet** (weather, maps, search, cloud AI, news and others). When you use them, the app sends those services only what is needed, as described in section 4.
- Passwords, tokens and keys you enter are kept in Android's secure storage (Keystore) and are only sent to the service they belong to.

## 2. Data accessed on the phone and why

The app only accesses what you allow. Each permission can be denied or revoked in Android settings; the features that depend on it then stop working.

| Data / permission | Used for | Leaves the phone? |
|---|---|---|
| **Notifications** (notification access) | Showing messages, calls and alerts on the glasses; replying, dismissing and controlling media | No, unless you turn on notification context for a cloud AI (section 4.3) |
| **Calendar** | Showing and creating events | Only as cloud AI context, if turned on |
| **Contacts** | Finding people by name to call or text | No |
| **Phone** (state, answer, call) | Showing who is calling, answering, declining and calling from the glasses | No |
| **SMS** (send) | Sending the text message you dictated | Goes through your carrier to the recipient you chose |
| **Location** | Local weather, turn-by-turn navigation, AI context (off by default) and plugins you install | Yes, to the services in sections 4.1 and 4.2 |
| **Microphone** (glasses and phone) | Voice commands, dictation, captions, teleprompter; the optional wake phrase ("Olá Jarvis"), heard by the phone microphone only with the option on and the glasses connected | **No.** Recognition runs on the phone (Whisper/sherpa-onnx), and so does the wake-phrase detector. Audio is not logged or sent, except to a plugin you install that asks for the microphone (section 4.6) |
| **Camera** (phone) | Camera app: the phone takes the picture and the glasses act as viewfinder and shutter | **No.** The preview (a small greyscale image) goes only to the glasses over Bluetooth. Photos stay in the phone gallery, in Pictures › VisorOS. Nothing is sent over the internet or to an AI. Location is written to a photo only if you turn that option on |
| **Bluetooth / nearby devices** | Connecting to the glasses and ring; reading accessory battery levels Android reports (or, if you turn on direct reading, by asking the glasses and the ring themselves) | No (phone ↔ glasses only) |
| **Phone screen** (accessibility service) | Showing on the glasses the text and buttons of the open app, and tapping, scrolling and typing **only when you command it** | **No.** Nothing read is stored, sent over the internet or to any AI. Password fields, the lock screen, the notification shade, permission screens and blocked apps (banking, payments, authenticators, password managers) are never read |
| **Exact alarms, Do Not Disturb, overlay, battery optimisation, start at boot** | On-time reminders, DND control, opening apps from the glasses, keeping the glasses connected | No |
| **Files you open or share with the app** | Reading documents on the glasses | Only if you ask a cloud AI to summarise or translate them |

## 3. Data stored on the phone

Settings, notes, tasks, transcripts, assistant conversations, the e-mail cache, recent routes and favourites stay in the app's private storage on the phone.

- **Deleting it:** remove items inside each app, or everything in Android Settings → Apps → VisorOS → Storage → Clear data. Uninstalling the app also deletes everything.
- **Downloaded models** (speech, Gemma, translation): kept on the phone and removable from each feature's screen.

## 4. Third-party services and what they receive

Using these services is optional and only happens when you use the related feature. Each service has its own privacy policy and, like any internet connection, also sees your IP address and technical connection data.

### 4.1 Weather, maps and navigation

| Service | When | What is sent |
|---|---|---|
| **Open-Meteo** (api.open-meteo.com, geocoding-api.open-meteo.com) | Weather on the dashboard and Weather app | Coordinates **rounded to 2 decimals (~1 km)** or the searched city name |
| **OpenStreetMap services**: tile.openstreetmap.org (map), Photon/komoot (search), Valhalla (valhalla1.openstreetmap.de) and OSRM (router.project-osrm.org) (routes), Overpass (overpass-api.de, overpass.kumi.systems, overpass.private.coffee) (streets, speed limits) | Built-in navigation | Search text, start and destination, your position during the route and the visible map area |
| **Google Maps Platform** (Routes, Places) | Only if you enter **your own** Google key | The same as above, sent to Google with your key |

### 4.2 Search, reading, news and quotes

| Service | When | What is sent |
|---|---|---|
| **DuckDuckGo**, with **Bing** as fallback | Web search | The search text |
| **Wikipedia** (pt.wikipedia.org) | Wikipedia search and reading | The search term |
| **Websites you open** in the app's browser | When you open the address | A normal web page request |
| **News feeds (RSS)**: Google News, g1, BBC News Brasil, The Verge and the ones you add | News widget, if on | Only the feed request |
| **Quotes**: AwesomeAPI (economia.awesomeapi.com.br), Yahoo Finance | Quotes widget, if on | The currency or asset codes you chose |

### 4.3 Artificial intelligence

- **On-device (nothing leaves the phone):** Gemma (Google AI Edge LiteRT-LM) and Gemini Nano (Android AICore, where available). Gemini Nano is provided by Android and is subject to Google's AICore terms.
- **Cloud, only if you enter your own key:** DeepSeek, Anthropic (Claude), Google (Gemini API), OpenAI, OpenRouter, Groq or any OpenAI-compatible server you set.
  - **What is sent:** your question or the content you asked for help with (a message to reply to, an e-mail, a document, a page, a transcript or text to translate). The **phone context you left on** under Assistant → Dados (Data) is sent too: date and time, battery and network, today's and tomorrow's events, up to 10 unread notifications (app, title and first line), tasks, notes and approximate location (off by default). The switch **"Enviar contexto do celular a provedores na nuvem"** in the same place decides whether calendar and notification excerpts go along with requests to a cloud provider; when off they are only used by on-device models. When you ask for an action (for example "what is on my calendar?"), the result of the tool used goes to the model that is answering.
  - **Who receives it:** it goes directly from your phone to the provider, with **your** key. We do not receive or store it. Each provider handles the data under its own policy.
- **"Conversation support" in captions:** only works after your explicit consent on the glasses.
- **Reporting an AI answer:** the report (reason, provider/model, date and your comment) is stored on the device under Assistant → Dados → Denúncias, where you can delete or export it. It only reaches us if you tap "Enviar ao desenvolvedor", which opens a pre-filled e-mail for you to send; the text of the question and of the answer is included only if you tick that option. We use it only to improve the app.

### 4.4 Model downloads

| Service | What is downloaded | What is sent |
|---|---|---|
| **GitHub** (github.com, sherpa-onnx project releases) | Whisper speech models | Only the download request |
| **Hugging Face** (huggingface.co) | Gemma model | Only the download request |
| **Google** (ML Kit) | Translation models | Only the download request |

### 4.5 Google libraries (ML Kit)

On-device translation, language identification and Gemini Nano use Google ML Kit. According to Google, ML Kit sends Google, over HTTPS, the following **for ML Kit's own diagnostics and usage analytics**:

- device information (manufacturer, model, Android version);
- app information (package name and version);
- performance metrics;
- feature configuration (for example the languages chosen);
- for GenAI, identifiers.

Google states it does not transfer this data to third parties. Details: https://developers.google.com/ml-kit/android-data-disclosure. The text you translate is processed on the device.

### 4.6 Services and code you configure yourself

- **E-mail:** the app connects to your account's IMAP/SMTP server (Gmail, iCloud, Outlook, Yahoo or other) with the app password you provide.
- **Terminal, Claude Code and OpenClaw:** the app connects to the SSH servers or gateway you add. Commands and text you send go to those servers. A gateway added with `http://` receives data **unencrypted** unless the network (for example Tailscale) already encrypts it.
- **Shortcuts:** a webhook shortcut sends the content you configured to the address you set.
- **Plugins (.ehpk):** plugins are **third-party code** you install. Depending on what a plugin declares and you allow, it may receive your location, glasses microphone audio, images you pick from the gallery and the glasses' serial number, and it may talk to the internet. The plugin's author is responsible for that data. Only install plugins you trust.
- **Text-to-speech:** uses the speech engine installed on Android (Samsung, Google or other), chosen by you in Android settings, under that vendor's policy.

### 4.7 Glasses and ring

The G2 glasses and R1 ring communicate with the phone over Bluetooth, directly, through the Even Enterprise SDK library. The Enterprise licence you import stays on the phone and is never logged.

## 5. Sharing

We do not sell data. We do not share data with advertisers or data brokers. The only transfers to third parties are those in section 4, made directly from your phone when you use the related feature.

## 6. Security

- Credentials are kept in the Android Keystore.
- Notification, message and e-mail content, microphone audio and the glasses licence are never logged.
- Connections to the services in section 4 use HTTPS, except `http://` addresses you add yourself (section 4.6) and the plugins' internal server, which runs inside the phone (127.0.0.1).

## 7. Children

VisorOS is not intended for anyone under 18 and does not knowingly collect children's data.

## 8. Your rights

We keep no servers or accounts, so the app's data stays under your control on the phone (section 3). For data sent to third parties (section 4), exercise your rights directly with each service. For questions, to ask us to delete an AI report you sent (section 4.3), or for any other request, write to **andrebadini@gmail.com**.

## 9. Changes

If this policy changes, the new version will be published at this address with an updated date. Significant changes will be announced in the app.

---

[Versão em português](privacy-policy.md)
