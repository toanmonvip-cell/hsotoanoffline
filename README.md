# TOAN HSO OFFLINE

Development checkpoint: Stage 43 — Original inventory grid integration diagnostic.

- Original Client snapshot: 995/995 files preserved by SHA-256 comparison with Stage 42.
- Reused original ShopTab grid renderer through a local adapter: 24 bag slots, five supported equipment slots, original source-derived icons when available, and GameMenu actions for wearing/removing items. Original CharacterInventoryTab and equipped appearance integration remain incomplete.
- Tested sword purchase, equip, unequip, item return, NPC quest and potion purchase, JAR import and RMS recovery on MicroEmulator.
- All 91 maps opened and rendered; two representative portal routes passed. Auto ran continuously for 60 seconds (60,017 ms), with attack activity, manual cancellation and a representative winter route.
- Final test counts: 60 UI/gameplay, 15 restart, 110 protocol, 650 map, 22 portal, 51 auto; total 908 PASS. Initial protocol harness compilation failure corrected by excluding an emulator-only test.
- Experimental Java ME conversion: 558 classes, version 45.3. Official CLDC preverification, Android acceptance and FPS measurement remain pending.
- Skill-specific effects, full original NPC features, original monster/boss AI, animated pets/mounts and fashion remain pending.
- Unlimited gold/gems and default EXP x999999999 retained.

Public repository: project status only. Original game source, assets and binary builds are not published here. Not a production release.

Target release: `TOAN_HSO_OFFLINE_V1.0.jar`.
