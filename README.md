# Presentations

Browser-based architecture decks, demos, and technical presentations, hosted via GitHub Pages from `main` `/docs`.

## Live Pages

- **Hub Page**: [`/presentations/`](https://wgirvingiii.github.io/presentations/) (`docs/index.html`)
  - Central landing directory for all hosted slide decks and interactive architecture diagrams.
- **Runner Fleet**: [`/presentations/runner-fleet/`](https://wgirvingiii.github.io/presentations/runner-fleet/) (`docs/runner-fleet/index.html`)
  - Self-hosted ephemeral GitHub Actions runner fleet architecture and operational design slides.
- **Voice AI Stack**: [`/presentations/voice-ai-stack/`](https://wgirvingiii.github.io/presentations/voice-ai-stack/) (`docs/voice-ai-stack/index.html`)
  - Interactive enterprise voice and conversational AI stack architecture diagram with flow filtering (Voice, Chat/SMS, Barge-In) and Mermaid export.

## Voice AI Stack: Online vs. Zero-CDN Offline Mode

The Voice AI Stack diagram includes two seamless modes:

1. **Online Mode (`index.html`)**: Interactive experience using dynamic styling and icon libraries via public CDNs (Tailwind CSS, Lucide Icons).
2. **Zero-CDN Offline Mode (`offline.html`)**: 100% self-contained variant with inline styles and native SVG icons. Requires zero external network calls, zero CDN requests, and functions completely air-gapped behind enterprise firewalls, Zscaler/SSE proxies, or offline local files.

### Mode Switching & Resilience
- Both pages include a header toggle button to switch between Online and Zero-CDN modes on demand.
- `index.html` includes automatic CDN health detection: if enterprise firewall rules block external CDNs, an alert banner slides in with a one-click redirect to Zero-CDN mode.

## License

Copyright (c) 2026 Warren Irving III. All rights reserved. Proprietary — no redistribution, copying, or modification without written permission.

