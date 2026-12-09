# TOAN HSO OFFLINE

Development checkpoint: Stage 40 — Original world completion diagnostic.

- Preserved all 995 original Client snapshot files by SHA-256 comparison with Stage 39. Experimental Java ME conversion: 545 classes; official CLDC preverification pending.
- Enabled all 91 audited source maps, with 12 new maps, 533 decorations, 42 NPC records and 341 additional monster spawn records. Two out-of-bounds source monsters omitted; two source NPCs intentionally lack sprites. Earlier omissions remain.
- Added 28 source-derived directed portal links (192 total, including earlier synthetic bridges). Automatic walking portal entry tested on two representative routes; ambiguous portals remain manual. One endpoint relocated to a reachable component.
- Final checks: map opening/render 650 PASS, automatic portal entry 22 PASS, gameplay 42 PASS, new-JVM persistence 15 PASS, protocol 110 PASS. The first map test failed at a zero-frame invisible NPC; corrected in final run.
- Original menu/inventory, individual skill effects, boss AI, auto training, pets/mounts/fashion, Android acceptance and FPS measurement remain pending.

Public repository: project status only. No original game source, assets or binaries published here. Not a production release.

Target release: `TOAN_HSO_OFFLINE_V1.0.jar`.
