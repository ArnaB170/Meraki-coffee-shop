MERAKI website — ready to deploy
=================================

FOLDER
  index.html    the website
  menu.jpg      the menu shown when visitors tap "Menu"
  video_1.mp4   <- ADD YOUR VIDEO HERE (rename "1205(1).mp4" to exactly this)

BEFORE YOU UPLOAD
1. Add the video. Smaller loads faster on mobile data (aim for under ~5-8 MB):
     ffmpeg -i "1205(1).mp4" -vf scale=1280:-2 -c:v libx264 -preset veryfast -crf 26 -g 15 -an -movflags +faststart video_1.mp4

2. Fill in your contact details. Open index.html, search for SITE_CONFIG, and edit:
     address, whatsapp (with +880), instagram, googleMaps
   Anything left empty is hidden on the site.

3. Fix the placeholder phone number and address printed inside menu.jpg
   (in the design tool you made the menu with), then export it again as menu.jpg.

DEPLOY (pick one, all free)
  Netlify Drop     go to app.netlify.com/drop and drag this whole folder in.
  GitHub Pages     push the folder to a repo -> Settings -> Pages -> Deploy from branch "main".
  Cloudflare Pages connect the GitHub repo; every push updates the site.

AFTER IT'S LIVE
  Open it on your phone over mobile data: check that the video plays while scrolling,
  that the menu opens, and that the phone's Back button closes it.
  File names are case-sensitive on servers: menu.jpg is not Menu.jpg.
