# Stremio → Infuse external player (legacy experiment)

An older macOS proof of concept for Stremio Web 5.0 that attempted to forward MPV-style playback links to Infuse through an AppleScript URL handler.

**Status:** historical source reference only. No current supported installer, maintained release or verified compatibility with modern Stremio/Infuse/macOS is provided. Do not register this handler as a production default based solely on the historical example.

The original experiment is preserved in [README history](https://github.com/olivergiangvu/stremio-infuse-external-player/commits/HEAD/README.md). Review the URL parsing and shell invocation before adapting it; untrusted URLs must not be interpolated into shell commands. No automatic installation is performed by this repository.
