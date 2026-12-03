# TranscribeHere 1.4 — Release notes

This is a complete project assembled from the uploaded TranscribeHere 1.3 source ZIP. Existing passage pages, icons, manifest, assessment logic, and other app files are retained.

## Main changes
- Compact Gemini floating panel (320 x 400 px default; responsive on phones).
- Header drag support using Pointer Events (mouse and touch).
- Visible lower-right resize handle with touch/mouse resizing.
- Close button and tap-outside-to-minimise; Escape also minimises.
- Position and dimensions saved in local storage.
- Panel is moved outside the GUI-zoomed body so GUI scaling does not enlarge it.
- Result metrics are sent to the Worker for context.
- Gemini prompts are rewritten to be polite, use actual words rather than IDs, and explain that JavaScript validates suggestions.
- Chat prompt receives result metrics and readable flagged-word descriptions.
- Service-worker cache bumped to transcribehere-v7.

## Deploy
1. Upload the contents of this folder to the root of the GitHub Pages repository, replacing matching files.
2. Deploy `cloudflare-worker/worker.js` to the existing Cloudflare Worker.
3. Keep the existing `GEMINI_API_KEY` secret and `ATTEMPT_STORE` KV binding.
4. Ensure `ALLOWED_ORIGINS` includes `https://an8kplayer.github.io` (origin only, no repository path).

No API key belongs in the project.
