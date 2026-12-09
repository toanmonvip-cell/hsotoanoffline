# TOAN HSO OFFLINE

Development checkpoint: Stage 37 — Original GameCanvas and WorldScreen integration (partial).

- Fixed literal escaped line endings in the generated JAR manifest. Direct JAR discovery and launch through MicroEmulator's launcher now work without specifying a MIDlet class.
- Experimental Java ME build: 535 classes; official CLDC preverification still pending.
- All 995 files in the original source snapshot preserved. A separate GameCanvas overlay enables a controlled local-only loop; the diagnostic subclass retains its own input and authoritative local update logic.
- Original WorldScreen rendering invoked on map 0, including original HP/MP HUD and controls. Offscreen render captured; original UI actions remain incomplete.
- Direct-import tests: 21 write/session checks and 12 restart/read checks passed, including basic attack fixture and RMS persistence. Protocol regression: 110 checks passed.
- Android J2ME Loader acceptance, original inventory, skill response packets, NPC/shop/quest, loot, map transitions and full original controller lifecycle remain pending.

Public repository: project status only. No original game source, assets or binaries published here. Not a production release.

Target release: `TOAN_HSO_OFFLINE_V1.0.jar`.
