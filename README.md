


## TranscribeHere 1.4 update

This release keeps the existing stenography passages, assessment engine, and pages from 1.3 while refining the optional Gemini result assistant.

- The compact Gemini panel is moved outside the GUI-scaled page body so it is not enlarged by the app's GUI zoom.
- The panel can be dragged by its header, resized with the lower-right handle, and minimised by its close button or by tapping outside it.
- Panel geometry is saved locally on the device.
- The result metrics shown on the page are sent with the flagged word pairs and short contexts for Gemini to explain the current assessment.
- Gemini is instructed to be polite, use actual words rather than internal IDs, and make conservative suggestions.
- JavaScript remains the only authority that validates corrections and recalculates scores.
- The service-worker cache is bumped to `transcribehere-v7`.

Cloudflare requirements remain the existing `GEMINI_API_KEY` secret, `ALLOWED_ORIGINS` including `https://an8kplayer.github.io`, and the KV binding named `ATTEMPT_STORE`. No new Worker or KV namespace is required if the existing deployment already has those configured.

Deploy `cloudflare-worker/worker.js` to the existing Worker after uploading the website files. Do not upload the API key to GitHub.
