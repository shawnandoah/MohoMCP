# install-staging/

A pre-arranged folder layout matching Moho's Scripts → Install Script…
menu expectations. Use this when `install-plugin.sh` can't write to
Moho's app bundle (e.g., macOS Sequoia + notarized Moho.app), or when
you prefer Moho's built-in installer over scripting.

## Why this exists

`install-plugin.sh` copies into `/Applications/Moho 14/Moho Pro.app/Contents/Resources/Support/Scripts/`.
On macOS Sequoia, that path is protected on notarized Developer ID
apps even outside SIP-protected `/System/`. Attempts via
`sudo xattr -cr` will not bypass it. The reliable workaround is to
let Moho install the scripts itself via its own menu, which writes
to the user-writable Application Support directory.

## Usage (macOS, recommended path)

1. In Moho, open Scripts → Install Script…
2. Select this entire `install-staging/` directory (or zip it first
   if your Moho version requires a single archive).
3. Moho copies the contents into:
   `~/Library/Application Support/Moho/scripts/`
   - `menu/MohoMCP/` → menu scripts and the MohoMCP module tree
   - `tool/MohoMCP_Poller.lua` → the polling tool
4. Restart Moho or use Scripts → Reload All Scripts.
5. Scripts menu now contains MohoMCP → Start/Stop MohoMCP Server.
6. Tool palette ("Other" group) gains the MohoMCP Poller (`?` icon).

## Usage (Windows / non-SIP-restricted environments)

Prefer `install-plugin.sh` (Bash via WSL/Git Bash) or
`install-plugin.bat` — they install directly into Moho's app
directory without needing this staging copy.

## Keeping in sync

These files are exact copies of `../moho-plugin/`. After editing
plugin source, mirror the change here too. A future commit may
script this sync, but for now: keep them aligned by hand.
