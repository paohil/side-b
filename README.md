# Side B

A cozy 3D room for the records you own, and the ones you wish you did.

Live at https://paohil.github.io/side-b/

One static page with no build step. Everything a visitor adds stays in their own browser, under `sideb_pub_v1_` keys, until they share their room or save it with a username. Then the room, its notes, visits and ratings are kept in Firebase (Firestore). `firestore.rules` is a copy of the published rules, with the word list left out. Album search, covers and 30-second previews come from Apple's public search (provided courtesy of iTunes), with Deezer as the fallback.

Set `WAITLIST_URL` near the top of the script in `index.html` to show the waitlist button in Settings.

The 3D scene uses [three.js](https://threejs.org) (MIT license).
