# Molly 0.2.0

**Already installed the original 0.2.0?** Download the replacement DMG below and reinstall it manually. The version number is unchanged, so Check for Updates won’t offer this fix. Discard any earlier installer.

**[Apple silicon](https://github.com/ChloeVPin/Molly-releases/releases/download/v0.2.0/Molly-0.2.0-Apple-Silicon.dmg)** · **[Intel Mac](https://github.com/ChloeVPin/Molly-releases/releases/download/v0.2.0/Molly-0.2.0-Intel.dmg)** · macOS 13 or later · [Checksums](https://github.com/ChloeVPin/Molly-releases/releases/download/v0.2.0/SHA256SUMS.txt)

**Goodbye, Electron. Hello, Rune.** We rewrote Molly in Rust and rebuilt every screen with Rune. Keep one chat in focus or split the window to follow several tasks at once.

![A sample Molly chat showing a plan, a test failure, and a command waiting for approval](review.png)

## Inside the workspace

- **Review changes.** Collapse all diffs to scan filenames, open the ones you care about, and leave a comment on a specific line.
- **Test a fix.** Browse files, search terminal output, and open a local server in the built-in browser alongside the chat.
- **Switch models.** Widen the picker to read long model names. Molly remembers the size when you reopen the app.
- **Rename a chat.** Open the title menu, choose Rename, then press Return or click away to save. Escape cancels.

## Installing 0.2.0

Quit Molly and back up `~/.molly`, `~/Library/Application Support/molly`, and `~/Library/Application Support/com.chloevpin.molly` if present. Open the new DMG, drag Molly into Applications, and choose **Replace**. Keep your data folders.

On first launch, Molly backs up the workspace and imports 0.1.2 chats and supported preferences. It keeps chats created in 0.2.0. If the old database is busy, quit the older app and reopen the replacement to retry.

This build is ad hoc signed and hasn’t been notarized by Apple. If macOS blocks the first launch, read [Apple’s guidance](https://support.apple.com/en-us/102445) before choosing **Open Anyway** in System Settings → Privacy & Security.

The ZIP and YAML files are for updates. Windows and Linux builds are coming soon.

[All releases](https://github.com/ChloeVPin/Molly-releases/releases) · [Contact support](mailto:hello@trymollyai.com)
