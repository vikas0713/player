# Drive Video Player

A static page for playing publicly shared Google Drive videos using Drive's embedded player.

Open `index.html` in a browser, or deploy this directory to GitHub Pages or Cloudflare Pages. Pass a Google Drive sharing URL in the `video` query parameter, URL-encoded:

```text
https://example.com/?video=https%3A%2F%2Fdrive.google.com%2Ffile%2Fd%2FFILE_ID%2Fview%3Fusp%3Dsharing
```

You can also enter a Drive link on the page. Share the video with **Anyone with the link** so visitors can view it. Playback is subject to Google Drive's availability and limits; browsers may block autoplay.
