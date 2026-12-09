# TOAN HSO OFFLINE

Development checkpoint: Stage 41 — Original combat and automation integration diagnostic.

- All 995 original Client snapshot files preserved; 91 runtime maps and 192 directed portal links retained.
- Reused offline AutoEngine for farming, skill selection, loot quality filtering, potion use and revival. Added local-map and level-based travel modes with 57 training bands; manual input cancels auto. Representative auto portal route tested, not all routes or sustained farming.
- Connected owl and three mount choices to per-character RMS and existing prototype combat/movement bonuses. No companion sprites or fashion restoration yet.
- Fixed movement state reset and redundant local repaint calls; combat cadence uses elapsed 200ms. No FPS measurement.
- Experimental Java ME conversion: 548 classes; official CLDC preverification pending.
- Final tests: 650 map render, 22 portal, 42 gameplay, 15 restart, 110 protocol, 24 automation and companion menu, 9 companion restart checks: 872 PASS. Initial concurrent emulator runs failed startup assertions; independent retries passed.
- Original inventory/NPC UI, skill-specific effects, original boss AI, companion animations, fashion, and Android acceptance remain pending.

Public repository: project status only. No original game source, assets or binaries published here. Not a production release.

Target release: `TOAN_HSO_OFFLINE_V1.0.jar`.
