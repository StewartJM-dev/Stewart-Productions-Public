STEWART PRODUCTIONS PUBLIC WEBSITE • V13 REVIEW COPY
Unpublished. This package does not change the existing site or any repository.

The design and Highland artwork are unchanged. The three release pages
include the existing lyric texts: all 11 Remember Thanksgiving tracks and
both standalone singles, Steel and Nail Prints and The Other Guy. Before We
Hang the Lights stays at track 10, immediately before Present on the Tree.

To preview the real routes, unzip into a folder and serve that folder with
a local web server, e.g. “python3 -m http.server 8000 --bind 127.0.0.1”,
then open http://127.0.0.1:8000 in your browser. Internet access is needed
for Audiomack players and external artwork and video links. The separate
single-file preview is for review; use this ZIP for deployment.

Before publishing:
1. Confirm the 13 existing lyric texts match the specific released recordings;
   check the previously missed Thanksgiving track and Steel first.
2. On an actual iPhone in Safari, play/pause on each release and verify the
   direct Audiomack fallback and Share button. Confirm the album plays the
   expected sequence and video links open the two intended videos.
3. Check the YouTube channel destination, confirm official artwork if replacing
   the single video stills, and add other social links only when confirmed.
4. Deploy only to the dedicated public repo, not the existing family repo.
   Once the live base URL is known, make the homepage og:image absolute
   for shared-link previews, then test the deployed URLs and preview cards.
   Analytics are optional and not configured in this build.

Checked privately: all four pages and the hero return HTTP 200 under a
project-style subpath; local navigation and anchors resolve; lyrics match
the selected source texts and order; homepage and hero are byte-for-byte
unchanged. Real-device rendering, external playback, and deployed share
previews are still unverified. No audio is included or hosted here.
