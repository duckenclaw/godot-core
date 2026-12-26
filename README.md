<!-- brand:top -->
![Game Core: Events, scenes, audio, saves.](.github/banner.png)

![Godot 4](https://img.shields.io/badge/Godot-4-009b4c?labelColor=2e2e2e&logo=godotengine&logoColor=white) ![language GDScript](https://img.shields.io/badge/language-GDScript-009b4c?labelColor=2e2e2e) ![license MIT](https://img.shields.io/badge/license-MIT-009b4c?labelColor=2e2e2e)

**[Portfolio](https://sen.duckenclaw.eu/portfolio/godot-game-kit)**
<!-- /brand:top -->

# Game Core (`core`)

Game-agnostic service layer (EventBus, SceneManager, AudioManager, SaveManager, Localization, Debug) as autoload singletons.

Part of the **[godot-game-kit](https://github.com/duckenclaw/godot-game-kit)** modular
template ecosystem — a set of reusable Godot 4 addons shared across FPS,
third-person, 2D sidescroller and top-down game templates.

## Install

**Git submodule (recommended)** — this repo is root-layout, so it drops straight
into a project's `addons/`:

```bash
git submodule add https://github.com/duckenclaw/godot-core addons/core
git submodule update --init
```

Then enable **Game Core** in *Project → Project Settings → Plugins*.

**Godot Asset Library** — an Asset-Library-compatible release (files wrapped under
`addons/core/`) is published per tagged version; search for "Game Core" in the
editor's AssetLib tab.

## Dependencies

none

## Versioning

Semantic versioning via git tags (`v1.0.0`). The Asset Library entry tracks tags.

## License

MIT — see [LICENSE](LICENSE).

<!-- brand:end -->
---

<a href="https://sen.duckenclaw.eu"><img src=".github/duckclaw-icon.png" width="40" alt="DuckenClaw"></a>

Made by [DuckenClaw](https://sen.duckenclaw.eu), game developer and designer. More projects in my [portfolio](https://sen.duckenclaw.eu/portfolio).
<!-- /brand:end -->
