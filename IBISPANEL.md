# IbisPanel: Wings foundation

This is IbisPanel's Wings source repository, derived from upstream Pterodactyl Wings v1.13.3. Startup and diagnostics output, the HTTP User-Agent and installer log heading identify IbisPanel Wings.

The [official Panel 2.0 requirements](https://docs.pterodactyl.io/v2/panel/requirements) identify Wings 1.13.2 and 1.13.3 as tested. This selects 1.13.3 alongside the Panel `v2.0.0-beta.2` foundation. The example Compose file builds the local source and keeps the existing paths and daemon account for node compatibility.

Build on Linux with Go 1.24 and the declared 1.24.1 toolchain. The module coordinate stays upstream until an owned, resolvable replacement is verified. The API's vendor media type, existing network and bridge names, Docker service labels, filesystems, Unix username and default config directory keep their existing contracts so this binary can read an existing installation.

Read `UPSTREAM.md`, `NOTICE`, and `LICENSE.upstream`. The root IbisPanel `LICENSE` was preserved. Shared [architecture and development instructions](https://github.com/IbisPanel/docs) cover contributions and future security updates. Independent daemon enhancements are deferred until protocol regression coverage exists.
