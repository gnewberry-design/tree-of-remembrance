# Tree of Remembrance — starter website
Open index.html locally to preview. Upload index.html and config.js to a GitHub Pages repository root, then enable Pages from the main branch. No GitHub account access was available to publish this directly.

The public submission form is deliberately disabled until a backend endpoint is configured. The backend must validate and rate-limit submissions, store photos privately pending approval, enforce administrator authentication, and return only approved public fields. Never expose submitter emails or unapproved photos. A public Apps Script endpoint must be tested for cross-origin requests before launch. The endpoint contract is GET returning {"records":[{"name":"...","photo":"https://...","tribute":"...","birth":"...","death":"...","scripture":"...","fallen":false}]} and POST accepting the form JSON and returning {"ok":true} only after durable storage. No backend or admin dashboard is included in this starter.

For music, add entries to config.js tracks: {title:'Amazing Grace',url:'music/amazing-grace.mp3'}. Upload only recordings you own or have permission to distribute. No recordings are bundled. Playback is visitor-initiated.

Automatic theme selection is preliminary; Easter is manual, and several holidays use approximate seasonal windows. The candle is a local visual action, not a persistent counter. Print supports browser Save as PDF. Individual memorial sharing, image export, archives, prayer requests and secure approval dashboard are future work. Sample names are fictional and never submitted.
