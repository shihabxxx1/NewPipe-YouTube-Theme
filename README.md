# NewPipe-YouTube-Theme

NewPipe v0.29.3 with YouTube Dark/Light Theme, Bottom Nav, Category Chips, Google Account Sign-In & Watch Page Redesign.

## What's New
- **Google Account Sign-In ("You" tab)**: Added **Add Google Account**, **Switch Account**, and **Sign out** options in the **You** tab via embedded Google Sign-In WebView (`GoogleLoginActivity`), plus quick Library shortcuts (History, Downloads, Settings).
- **Fixed Top Video Player**: The video player now stays pinned at the top while scrolling through video info, comments, and related videos (just like YouTube).
- **Removed Bottom 3-Tab Bar on Watch Page**: Related videos appear directly under the Comments preview card; tapping **Comments** or **`...more`** opens a YouTube-style panel with a close (`✕`) button.
- **Video Playback Error Fixes**: Updated `NewPipeExtractor` to `v0.27.2`, added automatic HTTP 403 / source error recovery (clears stale cached stream info, refreshes PO token, and reloads seamlessly up to 2 times), and improved `PoTokenProviderImpl` fallback stability.
