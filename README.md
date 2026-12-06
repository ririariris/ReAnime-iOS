# ReAnime iOS wrapper

A minimal SwiftUI + WKWebView wrapper for https://reanime.cz/home.

## Build

GitHub Actions builds an unsigned device IPA on pushes to `main` and via manual workflow dispatch.

The generated artifact is named `ReAnime-unsigned-IPA`. Download it from the repository's Actions run page, then sign it with your preferred sideloading tool.

## Notes

- WKWebView uses the persistent default website data store so cookies and website storage can persist between launches.
- Inline playback and WebKit Picture-in-Picture are enabled in the WKWebView configuration.
- PiP availability still depends on the website's video player and iOS WebKit support. The wrapper cannot force PiP for players that do not expose it.
- This build is intentionally unsigned. Signing and installation are the user's responsibility.
