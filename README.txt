VEDAMITA TRACKER — GitHub Pages starter

Files:
- vedamita-tracker/index.html — self-contained page (CSS and JavaScript inline)

Run locally:
- Open index.html in a modern browser. The intro video and Google Fonts need internet access.
- Cohorts and chapter progress are saved in that browser's localStorage on this device.

Publish with GitHub Pages:
1. Extract this ZIP.
2. Upload the contents of the vedamita-tracker folder to the root of your GitHub repository (so index.html is at the repo root).
3. In GitHub, open Settings → Pages.
4. Choose Deploy from a branch, select your main branch and /(root), then Save.
5. Wait for the Pages URL to appear.

Notes:
- The video is loaded directly from the URL in the supplied prompt.
- REVEAL_AT = 6.0 seconds and FAN_OPEN = 7.0 seconds in the inline JavaScript near the top of the script.
- If the peacock fan opens later/earlier, change FAN_OPEN. Change REVEAL_AT to the second when you want the app interface to appear.
- This starter saves data only in the current browser/device; it does not sync across users/devices yet.
