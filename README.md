# ReleaseNotes (local copy)

This workspace contains a local, standalone copy of the Release Notes for easy viewing.

Files created:
- `docs/ReleaseNotes.html` — the HTML file you can open in your browser.
- `docs/ReleaseNotes.css` — local stylesheet used by the HTML.

How to open
- Double-click `docs\ReleaseNotes.html` in Explorer to open it in your default browser.

Or run a simple local server (recommended to avoid "file://" CSS issues):

PowerShell (Windows):

```powershell
# from workspace root
python -m http.server 8000
# then open http://localhost:8000/docs/ReleaseNotes.html
```

Notes
- This is a read-only local copy generated from `C:\Program Files\Git\ReleaseNotes.html` and contains the note about enabling GPT-5 mini for all clients.
- If you want, I can (a) commit these files to a local Git repo, (b) copy them elsewhere, or (c) generate additional localized copies.
