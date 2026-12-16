MILO & LILA - talking pals web app
==================================

What's in this folder
- index.html            the whole game
- manifest.webmanifest  app name, icon and full-screen settings
- sw.js                 lets the app open with no internet after the first visit
- icon-192.png, icon-512.png, apple-touch-icon.png, icon.svg   app icons

1. Host it (the microphone needs HTTPS)
Upload all the files, unchanged, into one folder on any web server that serves
HTTPS. For example:
- your own IIS or nginx server with a valid TLS certificate
- a free static host such as GitHub Pages, Netlify or Cloudflare Pages
Browsers only allow the microphone on https:// pages (or localhost), so
the voice echo will not work from a file:// link or plain http://.

2. Install it on the phones
- Galaxy S26 Ultra (Chrome): open the https link, then in Chrome's menu choose
  "Add to home screen" / "Install app".
- iPhone 17 Pro (Safari): open the https link, tap Share, then "Add to Home Screen".
Open it from the new icon, tap Play, and allow the microphone when asked.

3. How to play
- Play room: talk and the pal repeats you in a squeaky voice. You can also tap
  the head, nose, belly, hands or feet. Lots of fast taps knock the pal over.
  If nobody plays for a while, the pal yawns and then naps (tap to wake).
- Kitchen: drag food to the pal's mouth, or just tap it.
- Bedroom: tap the lamp to put the pal to sleep and refill the sleep meter.
- Bathroom: rub the soap on the pal, then tap the shower.
- Rhymes: tap a nursery rhyme; the pal says it line by line while the words light up.
- The meters at the top go down slowly over time. A thought bubble shows what
  the pal needs.
- The round face at the top switches between Milo and Lila. Each has its own meters.
- Grown-ups: press and HOLD the lock for 1.5 seconds to turn the voice echo on or off,
  change mic sensitivity and squeaky level, or fill all meters.

Kid lock (4-digit grown-up code)
- Hold the padlock for 1.5 s, open Grown-ups and turn on "Kid lock". Choose a 4-digit code.
- With it on, the game goes full screen (Android), the back button is blocked, and Grown-ups
  settings and "Unlock and exit game" need the code.
- A web app cannot stop the phone's own home swipe. To stop that as well, use the phone's own lock:

  iPhone - Guided Access
  1. Settings > Accessibility > Guided Access: turn it on.
  2. Passcode Settings > Set Guided Access Passcode.
  3. Open Milo & Lila from the home screen, then triple-click the side button to start.
  4. To end: triple-click the side button, enter the passcode, tap End.

  Samsung Galaxy - Pin app
  1. Settings > Security and privacy > Other (or More) security settings > turn on Pin app
     (called "Pin windows" on some versions).
  2. Open Milo & Lila, open Recents, tap the app's icon at the top of its card, choose "Pin this app".
  3. To unpin with the button navigation bar: touch and hold Back and Recents together.
     Menu names can differ slightly between One UI versions.

Privacy
The voice is recorded into memory, played back once and then discarded.
Nothing is saved, uploaded or sent anywhere. There are no ads and no purchases.

Things to test on the real phones
- iPhone: Safari can move sound to the quiet earpiece while the mic is open.
  The app turns the mic off while a pal is talking to avoid this. If the voice
  still sounds quiet, turn the volume up.
- If the iPhone asks for the microphone every time, allow the microphone
  for this site in Safari's website settings.
- In a noisy room, set Mic sensitivity to Low. For a quiet toddler, set it to High.

Updating later
After you change any file, also change the CACHE name in sw.js (for example
milo-lila-v2) so the phones pick up the new version.
