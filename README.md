# TOAN HSO OFFLINE

Development checkpoint: Stage 42 — Original interface integration diagnostic.

- Preserved all 995 original Client snapshot files. Retained 91 map resources and 192 directed portal links; two representative portal routes retested, full map-render suite not rerun in this stage.
- Connected original GameMenu renderer to inventory listing, nearby NPC menus and potion shop via local callbacks and pagination. Original inventory grid and complete NPC interface remain pending; some screens use LCDUI.
- Verified menu rendering, nearby NPC touch, quest acceptance, potion purchase, loot pickup, direct JAR import and RMS recovery using MicroEmulator.
- Auto soak: 30 seconds with checks every five seconds, sustained attacks, manual cancellation and representative winter portal routing; not long-term acceptance.
- Experimental legacy Java ME conversion: 555 classes. Final checks: 50 UI/gameplay, 15 restart, 110 protocol, 39 automation, 22 portal; total 236 PASS.
- Individual skill effects, original monster/boss AI, companion sprites, fashion, official CLDC preverification and Android acceptance remain pending.
- Unlimited gold/gems and default EXP x999999999 retained.

Public repository: project status only. No original game source, assets or binaries published here. Not a production release.

Target release: `TOAN_HSO_OFFLINE_V1.0.jar`.
