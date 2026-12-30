# Dhaka Voice

Called Voicemail until 7.0.3 and Dhago Voice in 7.1. The new one installs over it.

An answering machine that runs on your Android phone. When you don't pick up, it answers, plays your greeting to the caller, records what they say and shows the message in its own app.

It is for people whose carrier has no voicemail. No root, no computer, no server, no account, no call forwarding.

<img src="docs/messages.png" width="240" alt="A new message, drawn as woven cloth"> <img src="docs/answering.png" width="240" alt="How calls are answered">

## Will it work on my phone?

| | |
| :--- | :--- |
| **Android** | 13 or newer |
| **Tested with real calls** | Xiaomi Redmi Note 11 (`2201117TG`), HyperOS 1, Android 13 |
| **Tested on an emulator** | Android 13 and 16 |
| **Everything else** | Unknown. Please [tell me](#reporting-a-problem) how it went |

It needs a part of Android that lets the system play into and record a phone call. Some phones leave that out. The app checks, and says so instead of answering calls it can't handle.

Calls through WhatsApp, Messenger and the like are not answered, only ordinary phone calls.

## Setting it up

You need Wi-Fi and about two minutes.

1. Install the APK from [Releases](https://github.com/gaurabxkc/android-voicemail/releases) and open it. Tap **Set up**.
2. Allow notifications.
3. Turn on developer options: the app opens the right screen, tap **Build number** seven times (**OS version** on a Xiaomi, **Software information > Build number** on a Samsung).
4. Tap **Pair in Wireless debugging**. Switch **Wireless debugging** on, tap it, then **Pair device with pairing code**.
5. A notification from Dhaka Voice appears on top. Tap **Enter code** and type the six digits. On a Xiaomi, Redmi or Poco the notification has number keys instead.

That's all. Record your own greeting in Answering > Greeting; until then callers hear one in your phone's reading voice.

**On a Xiaomi, Redmi or Poco** also switch on **USB debugging (Security settings)** in developer options. Without it the app can't start itself again, and callers show up without their contact name.

**If you can't type the code** (Xiaomi, Redmi and Poco; version 7.0 always has this): go to Settings > Notifications & Control center > **Notification shade**, choose **Android**, and try again. You can change it back after setup.

### After a restart

Android stops everything the app started, so voicemail comes back once the phone is unlocked and on a Wi-Fi you have approved. To approve one: join it while voicemail is running, then Answering > Settings > **Approve this Wi-Fi**. Leave USB debugging on.

## What it can do

- **Messages** you can play, search, share and delete, each drawn as a strip of cloth woven from the sound.
- **Ringing time** of your choice, shorter on Do Not Disturb and for numbers you don't know.
- **Rules for people:** never send them to voicemail, send them straight away, or play them another greeting.
- **A card during the call:** send it to voicemail now, listen in while they talk, pick up after all, or hang up.
- A home screen widget and a Quick Settings tile.

## Good to know

- **It answers the call.** The caller pays for it like any answered call.
- **During a WhatsApp or Messenger call** it still answers ordinary calls, which interrupts the other one.
- **Phone off or without signal:** nothing can answer then. Only a carrier can.
- **In your Phone app** the call shows as missed.
- **Recording calls** is regulated in many places. Tell callers in your greeting that they are leaving a message, and check the rules where you live.

## Privacy

Nothing leaves the phone. See [PRIVACY.md](PRIVACY.md).

## Removing it

Uninstall the app; its engine stops within two minutes. Your messages stay in the `voicemail` folder until you delete it. In developer options you can remove "voicemail@phone" from the paired devices and switch debugging off.

## Reporting a problem

Answering > Settings > **Share log** makes a log without names or phone numbers. Read it before you post it in an [issue](https://github.com/gaurabxkc/android-voicemail/issues). Say which phone and Android version you have.

## Licence

Copyright (C) 2026 Gaurab. The app is free to use. Its source code is not published. There is no warranty.

## Credits

Typefaces, all under the SIL Open Font License (texts inside the APK, in `assets/fonts/`): [Anek Devanagari](https://github.com/EkType/Anek) (line height tightened for this app), [Figtree](https://github.com/erikdkennedy/figtree), [Fraunces](https://github.com/undercasetype/Fraunces), [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono).
