## Featured Projects

- **[coma](https://github.com/mrazza/coma)** (`Zig`) — Zero-dependency LLM agent harness written in native Zig. Uses `comptime` reflection for type-safe tool registration, non-blocking `std.Io` for concurrent tool execution, explicit allocators (~5 MB footprint), and a built-in ACP stdio server.
- **[smoc](https://github.com/mrazza/smoc)** (`C#`, `.NET 10`) — Cross-platform terminal music player (TUI) supporting Subsonic-compatible servers, YouTube Music, and SoundCloud, with Sixel album art, a real-time frequency spectrum visualizer, and persistent playback sessions.
- **[swbd](https://github.com/mrazza/swbd)** (`C#`, `.NET 10`, `Linux`) — Lightweight, plugin-driven global hotkey daemon for Wayland and X11 built on `evdev`/`uinput`. Uses a zero-polling `epoll_wait` loop with `inotify` hotplugging, passive read-only device access until key swallowing is needed, `SIGHUP` live reload, and isolated dynamic plugins (including TeamSpeak 6 Remote Apps).
- **[Leiter](https://github.com/mrazza/Leiter)** & **[LeiterWatercolorStudio](https://github.com/mrazza/LeiterWatercolorStudio)** (`C#`, `.NET 10`, `Avalonia`) — Pure-C# image processing, computer vision, and non-photorealistic rendering library (CIELAB/CIEDE2000, EGBI/Mean-Shift/GrabCut segmentation, visual saliency, Jump Flooding distance fields, FXAA, and a multi-stage photo watercolorization pipeline) paired with a cross-platform desktop studio for inspecting and tuning every stage.
- **[valve-server-manager](https://github.com/mrazza/valve-server-manager)** (`Rust`) — Cross-platform TUI for managing Valve Steam Datagram Relay (SDR) regions in games like CS2 and Deadlock. Pulls live relay topology from Steam, pings PoPs concurrently, and manages OS firewall rules (`iptables` on Linux, `netsh` on Windows).
- **[goose-mm-bridge](https://github.com/mrazza/goose-mm-bridge)** (`Python`) — ACP client bridge connecting AI agents (Goose, Hermes) to Mattermost threads and DMs, with per-user Linux UID/GID process isolation and an embedded FastMCP server exposing Mattermost tools back to the agent.

## Also Notable

- **[cctv-home-occupancy](https://github.com/mrazza/cctv-home-occupancy)** (`Python`, [dashboard](https://github.com/mrazza/cctv-home-occupancy-panel) in `TypeScript`) — CPU-optimized local RTSP presence pipeline using OpenCV motion gating, YOLOv8/ByteTrack directional tripwires, and a FastAPI backend.
- **[razza-overlay](https://github.com/mrazza/razza-overlay)** (`Gentoo`, [portage-dotnet-deps](https://github.com/mrazza/portage-dotnet-deps), [portage-rust-deps](https://github.com/mrazza/portage-rust-deps)) — Personal Gentoo Portage overlay along with NuGet and Cargo ebuild dependency generators.
- **[path-data](https://github.com/mrazza/path-data)** (`C#`, archived) — Real-time HTTP and gRPC API exposing arrival and station data for the PATH rapid transit system.
- **[gonav](https://github.com/mrazza/gonav)** (`Go`, archived) — Reverse-engineered Source Engine binary `.nav` mesh parser with quadtree spatial lookups and A* pathfinding.
- **[fujitsu-ar-reg1u](https://github.com/mrazza/fujitsu-ar-reg1u)** (`Hardware / IR`) — Reverse-engineered infrared pulse timing and 128-bit command protocol specification for Fujitsu mini-split remotes.

---

[View all repositories →](https://github.com/mrazza?tab=repositories)
