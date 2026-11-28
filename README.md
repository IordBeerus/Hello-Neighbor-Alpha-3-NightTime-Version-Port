# Hello Neighbor Alpha 3 — NightTime Version, browser port

An unofficial WebAssembly + WebGPU port of *Hello Neighbor Alpha 3* (the NightTime build), made with the UEWASM toolchain. The original Unreal Engine 3 game code runs in the browser with real pthreads, 64-bit WebAssembly memory and a 5.6 GB guest heap; D3D11 draw calls are translated to WebGPU.

**The game's content is not in this repository.** `data/` (about 1 GB: `data/index.txt` plus the `data/<id>` parts) is the game's own cooked content taken from a retail install. It has to be built from your own copy of the game — see *Game data* below. Without it the page loads the engine and then reports that the game files are unavailable.

## Contents

| file | what it is |
|---|---|
| `index.html` | page shell: canvas and render size, frame counter, stall supervisor |
| `game.js` | Emscripten runtime plus the port runtime (content streaming, saves, debug panel, WebGPU bridge) |
| `game.wasm.0` … `game.wasm.9` | the recompiled game, ~226 MB in 24 MiB parts, streamed straight into `WebAssembly.instantiateStreaming` |
| `coi-sw.js` | service worker that adds the cross-origin isolation headers when the host cannot |
| `_headers` | the same headers for Netlify / Cloudflare Pages |
| `favicon.ico` | icon |

## Requirements

- 64-bit Chromium, Chrome / Edge / Brave 121 or newer. It needs WebGPU **and** 64-bit WebAssembly memory (`memory64`); the page says so on startup if the browser is too old.
- About 10 GB of free RAM. The guest heap is 5.6 GB and the browser's own share brings the process to roughly 9.2 GB while the game runs. On a 16 GB machine, close other browsers first: when Windows runs out of memory, Chromium kills the tab with `Out of memory` and the page cannot prevent that.
- A GPU that WebGPU supports.

## Game data

Build `data/` from your own Steam install with the UEWASM port builder — the important arguments are `game_root` and `compress`:

```py
build.build_wasm(port, opt="-O3", threads="real", renderer="webgpu",
                 game_root=r"C:\Program Files (x86)\Steam\steamapps\common\Hello Neighbor Alpha 3",
                 exe_rel=r"HelloNeighborReborn\Binaries\Win64\HelloNeighborReborn-Win64-Shipping.exe",
                 size=(960, 540), part_mb=24, compress=True,
                 mem_mb=5632, mem64=True, mem_limit_gb=3)
```

It reads the install, packs the files the game opens into `data/<id>` parts of 24 MiB, and writes `data/index.txt`; drop the result next to `index.html`. The builder itself is not part of this repository.

The engine reads the content on demand in 1 MB blocks with a 128–256 MB cache, so the first minutes of play pull a few hundred MB and later reads mostly hit the cache. To serve `data/` from somewhere else, set `Module.uewDataUrl` to its URL before `game.js` loads.

## Running it

Any static host works. It must send these two headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

`_headers` configures that on Netlify and Cloudflare Pages. On a host where you cannot set headers (GitHub Pages, for example), `index.html` registers `coi-sw.js`, which adds them and reloads the page once. Localhost counts as a secure context, so a plain static server is enough locally:

```
python -m http.server 8100
```

then open <http://localhost:8100/>. If the page ends up saying *"This host blocks the isolation real threads need"*, the host stripped the headers and you need a host that really sends them.

## Options

Pass these in the URL:

| flag | effect |
|---|---|
| `?lowmem=1` | 848×480 render and a 128 MB cache — the setting that booted most reliably on a 16 GB machine |
| `?res=WxH`, `?res=native` | render size. Below 480 lines the game crashes during startup (a null function call at 640×360), so 848×480 is the floor |
| `?cachemb=MB` | size of the streamed-content cache, default 256 |
| `?fps=0` / `?fps=1` | frame counter; Ctrl+Shift+F toggles it and the choice is remembered |
| `?arg=…` | extra command-line argument for the game, repeatable |
| `?autorecover=1` | reload the page when it stops presenting frames. Off by default: a reload does not free the old 5.6 GB heap (measured 7.0 → 13.2 GB), so on a small machine it makes things worse |
| `?stallgrace=SECONDS` | how long frames may stop before the supervisor reports it, default 10 |
| `?norecover=1` | keep the supervisor's dump, disable recovery |

## What to expect

- **First frame after 75–95 s.** The wasm compiles while it downloads, then the game loads its content. The status line shows the phases.
- **7–9 fps at 848×480** on the development machine. Guest code runs on the CPU inside wasm, so the frame rate is CPU-bound; a faster CPU helps more than a faster GPU.
- **Boots are not fully reliable.** Under memory pressure about one boot in four never presents a frame, and a long session can stop presenting after a few minutes. The page does not sit there silently: it dumps every guest thread when frames stop for 10 s, and a guest thread stuck holding the port's lock is dumped at 20 s and force-exited at 45 s, which returns the tab to the page.
- Saves live in the browser's storage for this origin; clearing site data removes them.

## Legal

Unofficial, non-commercial fan experiment; not affiliated with or endorsed by tinyBuild or Dynamic Pixels. No game content files are distributed here — you need to own *Hello Neighbor Alpha 3* to build `data/` and play. Remove this repository if the rights holders ask.
