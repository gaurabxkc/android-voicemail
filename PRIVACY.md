# Privacy

The app has no server, no account, no ads and no analytics. Nothing it records or reads is sent anywhere.

**What it keeps, all on your phone**
- Messages, with the caller's name and number, in the `voicemail` folder. You delete them in the app. Any app you have given access to all files can read that folder. Music players and other media apps don't get to see it.
- Your greetings, settings and rules, in the same folder.
- Two logs. The engine's own names the callers. They are cut short by themselves.

**What it reads**
- The number of whoever is calling, and your contacts and call log, to show a name. Nothing is copied from them except that name.

**Why it asks for what it asks for**

| Permission | Reason |
| :--- | :--- |
| Pairing with Wireless debugging | Lets its engine answer calls and use call audio, which Android keeps from ordinary apps |
| Internet, network state | Only to reach that engine and Wireless debugging inside the phone, and to notice Wi-Fi |
| All files | Messages live in a folder of your own, so they survive an uninstall |
| Display over other apps | The card during a call |
| Microphone | Recording your greeting |
| Notifications | New messages, and the pairing code |
| Ongoing calls | Being told at once when the phone rings |

**The engine is powerful.** It has the rights of Android's debugging user, which can do much more than an app. It listens only inside the phone and answers only this app. Pairing can be undone at any time in developer options.

**If you share a message or a log**, it goes to the app you pick, and only then.
