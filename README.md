# Heinrey & Navier — Wedding Invitation

An interactive storybook wedding invitation, made for phones.

Guests tap the golden heart to open an emerald storybook, watch three pages turn and a paper pop-up rise, then step into the rose garden. The page then shows a letter, a scratch-to-reveal date, a countdown, the day's schedule, the venue, the dress code and an RSVP sent through WhatsApp.

## Files
- `index.html` – the whole invitation (React, Tailwind CSS and htm, loaded from a CDN)
- `hero.jpg` – the couple's picture
- `music.mp3` – the background waltz
- `.nojekyll` – tells GitHub Pages to serve the files as they are

## Publish with GitHub Pages
1. Create a new **public** repository on GitHub, for example `heinrey-navier`.
2. Click **Add file → Upload files**, drag in all the files from this folder (including `.nojekyll`), and click **Commit changes**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, then click **Save**.
5. After a minute or two, your invitation will be live at
   `https://YOUR-USERNAME.github.io/heinrey-navier/`

## Editing the details
Open `index.html` and look for the `const W = {` block near the top of the script. Change the date, times, venue and RSVP deadline there.

To have replies go straight to the couple, find `https://wa.me/?text=` and add the phone number with country code and no `+` or spaces, for example `https://wa.me/94771234567?text=`.
