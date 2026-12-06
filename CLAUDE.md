
## Notes copied from Claude memory (2026-12-06)

## project_ktorrent_remove_scrub_plugin

Built 2026-10-12. C++ plugin for the Flatpak KTorrent (org.kde.ktorrent, 26.04.3, runtime org.kde.Platform 6.11). The apt ktorrent 25.12.3 is also installed but the user runs the Flatpak one.

- Project: `/media/william/8TB-DRIVE/Projects-claude/ktorrent-remove-scrub/` (`plugin/` = source, `upstream/` = ktorrent + libktorrent v26.04.3 checkouts used for headers only, gitignored). Public repo since 2026-10-12: https://github.com/theRoadLessOrdinary/ktorrent-remove-scrub (GPL-2.0-or-later, credited to "Bill in KCMO"). User tested it in the real KTorrent 2026-10-12 and confirmed it works.
- Adds a right-click item at the bottom of the torrent menu: "Remove Torrent and Delete .torrent File". Removes the selected torrent(s) with data_too=false, then unlinks the file in the torrent's load URL (`URL=` in `torN/stats`) if it is a local `*.torrent` file. No confirmation dialog, no trash.
- Build: `plugin/build.sh` (runs cmake inside `flatpak run --devel org.kde.ktorrent`; needs org.kde.Sdk//6.11, installed user-level). Install: `plugin/install.sh` (copies the .so to `~/.var/app/org.kde.ktorrent/plugins/ktorrent_plugins/` and sets a `flatpak override --user` QT_PLUGIN_PATH).
- After a Flatpak KTorrent update to a new release: re-checkout `upstream/` at the matching tag, update the version numbers in `plugin/stubs/libktorrent_version.h` and `plugin/CMakeLists.txt`, rebuild, reinstall. If the plugin item disappears after an update, this is why.
- Multi-select relies on `ViewModel::Item` having the torrent pointer as its first member (private layout); pointers are validated against the queue manager, with fallback to the current torrent.

**Test gotcha:** an isolated test instance (own HOME, `dbus-run-session`, Xvfb) works, but the private bus starts a second xdg-document-portal that takes down the real `/run/user/1000/doc` mount when it exits, after which `flatpak run` fails with "bwrap: Can't find source path /run/user/1000/doc/by-app/...". Fix: `systemctl --user restart xdg-document-portal`. Also `/tmp` is private inside the sandbox, so test files must live elsewhere (e.g. the 8TB drive).

**2026-11-22:** Flatpak KTorrent auto-updated to 26.08.3 (Nov 10); the 26.04.3 plugin build then crashed KTorrent (SIGSEGV in libQt6Core about 16 s after start, Nov 20 and Nov 22). Fixed by the update steps above: upstream checkouts at v26.08.3, version numbers 26.8.3, build.sh + install.sh. Verified running 2+ minutes with the plugin loaded, no new core dump.
