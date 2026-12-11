ALI GYM CLIENTS - FIRST INSTALLABLE VERSION

WHAT IT DOES
- Add and edit gym clients
- Track membership/PT service, total fee, partial payments and outstanding balance
- Set follow-up dates and appointment date/times
- Search and filter clients
- Open WhatsApp with a prepared payment follow-up message
- Export and import a JSON backup
- Works as an installable PWA when hosted over HTTPS

IMPORTANT PRIVACY / STORAGE LIMITATION
This first version saves data only in the browser storage on the device where it is used.
It does NOT have cloud sync, a server login, or automatic cross-device backup.
Anyone with access to the same unlocked browser profile may be able to see the data.
Export backups regularly and keep them somewhere private.
Do not enter card numbers, passwords, or other highly sensitive information.

HOW TO PUT IT ONLINE
1. On a computer, open https://app.netlify.com/drop
2. Sign in or create a Netlify account.
3. Unzip this project folder.
4. Drag the whole unzipped folder (the folder containing index.html) onto the Netlify Drop page.
5. Netlify will publish it and give you an HTTPS website address.
6. Open that address on your Android/iPhone.
7. Android Chrome: menu (three dots) > Install app / Add to Home screen.
   iPhone Safari: Share > Add to Home Screen.

You can also host it on any HTTPS static web host. Keep index.html, manifest.webmanifest and sw.js together.

NEXT DEVELOPMENT STEP
For secure private login and syncing between phones, connect a backend database and authentication (for example, Supabase or Firebase). This is not included in this local-first starter.
