# TOAN HSO OFFLINE

Development checkpoint: Stage 35 — Original Player and World Interaction Diagnostic.

- Original source snapshot: all 995 files preserved (SHA-256 comparison).
- Experimental legacy Java ME build: 522 classes, not officially CLDC-preverified.
- Map 0 original Player, NPC and monster rendering; original idle/walk animation step and basic attack pose, local movement protocol, diagnostic touch controls and vitals.
- Explicit MIDlet launch in MicroEmulator: 22 checks passed, including an independent offscreen render and a combat fixture. Direct framebuffer-change and direct JAR-import attempts did not pass.
- Protocol and bootstrap regression: 110 checks passed.
- Full original WorldScreen/GameCanvas lifecycle, original inventory and skill protocol, persistence, all-map integration and Android acceptance remain pending. The diagnostic uses a memory-only profile and is not a production game.

This public repository contains project status only. Original game source, assets and binary builds are not published here.

Target release: `TOAN_HSO_OFFLINE_V1.0.jar`.
