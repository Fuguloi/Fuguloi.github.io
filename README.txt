PUTTING YOUR SITE ONLINE: THE FULL STEP-BY-STEP GUIDE
The Five Dimensions of Affection (free test + library)

You do NOT have to do this all in one day. Each part stands alone. Stop after any part and
come back later. Everything here is free.

=====================================================================
WHAT YOU NEED (CHECKLIST)
=====================================================================
[ ] A computer is easiest. A phone can work, but uploading files is clumsier there.
[ ] An email address you can open.
[ ] About 30 to 45 minutes in total (you can split it).
[ ] The file "five-dimensions-public-site.zip" (it has 3 files you upload:
    index.html, robots.txt, sitemap.xml)
[ ] A Google account (any Gmail) for Part 6.
[ ] A simple username in mind: lowercase letters/numbers, no spaces.
    It will become your web address, for example: https://yourname.github.io

HOW IT WORKS (SO IT MAKES SENSE)
- GitHub is a free place that stores files.
- GitHub Pages is a free feature that turns those files into a real website.
- Google Search Console is a free tool where you tell Google your site exists.
- Your site will be a public page. Anyone with the address can open it and take the test.

=====================================================================
PART 1. PREPARE THE FILES  (5 minutes)
=====================================================================
1. Download "five-dimensions-public-site.zip".
2. Unzip it:
   - Windows: right-click the zip > Extract All.
   - Mac: double-click the zip.
   - iPhone: open the Files app and tap the zip once.
   - Android: open Files by Google, tap the zip, tap Extract.
3. You should now see: index.html, robots.txt, sitemap.xml, README.txt.
   (GitHub cannot unpack a zip for you, so you upload these files, not the zip.)

=====================================================================
PART 2. MAKE A GITHUB ACCOUNT  (5 minutes)
=====================================================================
1. Go to github.com and click Sign up.
2. Enter your email, a password, and a username.
   Your username is part of your website address, so pick one you like. Remember it.
3. Solve the puzzle, then enter the code GitHub emails to you.
4. Choose the FREE plan if asked.

=====================================================================
PART 3. CREATE THE "REPOSITORY" (YOUR FOLDER)  (3 minutes)
=====================================================================
1. In the upper-right corner click the "+" and choose New repository.
2. Repository name: type exactly   YOURUSERNAME.github.io
   Example: if your username is fugu123, the name is fugu123.github.io
   It must match your username exactly and be all lowercase.
3. Choose Public. (Free GitHub Pages needs a public repository.)
4. Turn "Add a README file" ON.
5. Click Create repository.

=====================================================================
PART 4. UPLOAD THE FILES  (5 minutes)
=====================================================================
1. Inside your new repository click Add file > Upload files.
2. Drag in these 3 files, or click "choose your files" and select them:
      index.html
      robots.txt
      sitemap.xml
   Important: upload the files themselves, not a folder and not the zip.
   index.html must sit at the top level of the repository.
3. Scroll down and click Commit changes (the green button).

=====================================================================
PART 5. TURN THE WEBSITE ON  (2 minutes + a short wait)
=====================================================================
1. Click the Settings tab (if you can't see it, use the "..." menu).
2. In the left sidebar, under "Code and automation", click Pages.
3. Under "Build and deployment" > Source choose: Deploy from a branch.
4. Under Branch choose "main" and the folder "/ (root)", then click Save.
5. Wait. GitHub says it can take up to 10 minutes.
6. Open  https://YOURUSERNAME.github.io  in your browser. Your site should appear.
   If you see "404", wait a few more minutes and refresh.

=====================================================================
PART 6. PUT YOUR REAL ADDRESS INTO THE FILES  (5 minutes)
=====================================================================
The three files contain the placeholder   YOUR-USERNAME   (for example in
"https://YOUR-USERNAME.github.io/"). Replace it with your real GitHub username.
(Tip: if you send me your username I can give you files with it already filled in, and
you can skip this part.)

For each file (index.html, robots.txt, sitemap.xml):
1. Click the file in your repository.
2. Click the pencil icon (Edit this file).
3. Use your browser's find (Ctrl+F or Cmd+F) to locate YOUR-USERNAME and change it.
   index.html has it in 2 places; robots.txt and sitemap.xml have it once each.
   Note: index.html is a long file. Find the places near the very top of the file.
4. Click Commit changes.

=====================================================================
PART 7. TELL GOOGLE YOUR SITE EXISTS  (10 minutes)
=====================================================================
A. Add your site to Google Search Console
1. Go to search.google.com/search-console and sign in with your Google account.
2. Click Add property.
3. Choose URL prefix (the right-hand box).
4. Enter your full address including https:// and the final slash:
      https://YOURUSERNAME.github.io/
   Click Continue.

B. Verify that the site is yours (pick ONE method)
Method 1 (recommended): HTML file
1. Google shows a file to download (its name looks like googleXXXXXXXX.html).
2. Download it.
3. In your repository click Add file > Upload files, upload that file, and Commit changes.
4. Go back to Search Console and click Verify.
Method 2: HTML tag
1. Google shows a line starting with <meta name="google-site-verification" ...>
2. Copy it. In your repository open index.html, click the pencil icon, and paste the line
   just under the <head> tag near the top. Commit changes.
3. Go back to Search Console and click Verify.

C. Submit your sitemap
1. In the left menu click Sitemaps.
2. In the box type:   sitemap.xml
3. Click Submit. The status should change to Success after a while (hours to days).

D. Ask Google to look at your page
1. In the search bar at the top of Search Console, paste:  https://YOURUSERNAME.github.io/
   and press Enter (this is the URL Inspection tool).
2. If it says the page is not on Google, click Request indexing.
   Quota is limited, so do this once and be patient.

=====================================================================
PART 8. WHAT TO EXPECT
=====================================================================
- Showing up in Google can take days or even a few weeks. Nobody can guarantee it or the ranking.
- To check: search Google for   site:YOURUSERNAME.github.io   . If your page appears, it is indexed.
- Sharing the link yourself (stories, friends, groups) is what brings people in at first.
- The test works for anyone with the link, with or without Google.

=====================================================================
PART 9. CHANGING THE SITE LATER
=====================================================================
- To update the page: in your repository click Add file > Upload files, upload a new
  index.html with the same name, and Commit changes. Wait a few minutes.
- Visitors' answers are saved only on their own device. You collect nothing.

=====================================================================
IF SOMETHING GOES WRONG
=====================================================================
"404 - There isn't a GitHub Pages site here"
  - Wait 10 minutes and refresh.
  - Check the repository name is EXACTLY  YOURUSERNAME.github.io  (lowercase).
  - Check index.html is at the top level, not inside a folder.
  - Check Settings > Pages shows Deploy from a branch, main, / (root).
Page looks blank
  - Refresh the page. Try another browser. The test needs JavaScript turned on.
Google "Verify" fails
  - The verification file must be at the top level of the repository and the site must be live.
  - Wait a few minutes after uploading, then click Verify again.
Sitemap "Couldn't fetch"
  - Check https://YOURUSERNAME.github.io/sitemap.xml opens in your browser.
  - Make sure YOUR-USERNAME was replaced inside sitemap.xml.
I'm stuck on a step
  - Take a screenshot, tell me which step you're on, and I'll walk through it with you.

A last note: this is a reflective tool, not a diagnosis. The disclaimer line is already at
the bottom of the page.
