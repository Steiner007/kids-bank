# Kids Bank

A piggy bank app for Lincoln, Leah and Lyla. Pick a kid at the top, tap **Add money** or **Spent money**, type the amount and what it was for. Each kid has their own balance and history.

Live at https://steiner007.github.io/kids-bank/

## Same balance on more than one phone

The first time you open it, tap **Start our bank**. That makes a 12-character family code and puts it at the end of the address.
Tap the gear at the top right to see the code or copy the share link. Anyone who opens the share link, or types the code under
"Already have a family code?", sees the same balances and can add or take out money.

## Online save

Entries are saved in the Firebase project that Lugnut Lane already uses (`banks/<family code>/entries`).
`firestore.rules` is the Lugnut Lane rules file with one block added for Kids Bank. To turn on the online save:
Firebase console > lugnut-lane > Firestore Database > Rules, replace everything with `firestore.rules`, then Publish.
Until then, each phone keeps its own copy and syncs once the rules are published.

If Lugnut Lane's own `firestore.rules` is pasted into the console later, keep the Kids Bank block, or the bank stops syncing.
