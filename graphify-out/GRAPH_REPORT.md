# Graph Report - sashakhristenko-source.github.io  (2026-12-17)

## Corpus Check
- Corpus is ~19,869 words - fits in a single context window. You may not need a graph.

## Summary
- 145 nodes · 186 edges · 15 communities
- Extraction: 71% EXTRACTED · 29% INFERRED · 0% AMBIGUOUS · INFERRED: 54 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- VOIDWEB Page Copy & Audio
- Local Business Demo Pages
- Reel Poster (Drums + 808)
- Background Web Animation
- Preset Browser Shot
- Void Preset Shot
- Astral Preset Shot
- Plugin Poster
- Beat Preset Shot
- Sales Funnel & Checkout
- Social Preview Image
- Drift Preset Shot
- Spirit Preset Shot
- Signal Preset Shot
- Site Root & README

## God Nodes (most connected - your core abstractions)
1. `Local-business preview landing page template` - 10 edges
2. `wireDemos()` - 10 edges
3. `VOIDWEB 2.2 'Void' Screenshot (Preset 28/80 COLLAPSE)` - 9 edges
4. `i18n language switcher script (data-es/data-en/data-ru, localStorage demo-lang)` - 8 edges
5. `Preset Browser Overlay` - 8 edges
6. `VOIDWEB 2.2 Synth UI` - 7 edges
7. `VOIDWEB 2.2 Screenshot (Orbital Bell preset)` - 7 edges
8. `setReelSound()` - 6 edges
9. `VOIDWEB Plugin UI` - 6 edges
10. `VOIDWEB 2.1 Synth UI` - 6 edges

## Surprising Connections (you probably didn't know these)
- `Taller mecánico 24 horas S.N (24h car workshop, Benicalap) preview landing page` --semantically_similar_to--> `Auto Repair (car workshop, Jesús, Valencia) preview landing page`  [INFERRED] [semantically similar]
  demo/taller24/index.html → demo/autorepair/index.html
- `Naira nails (nail salon, C/ de Jesús) preview landing page` --semantically_similar_to--> `N. D. A. salón de belleza (nail salon & academy, Eixample) preview landing page`  [INFERRED] [semantically similar]
  demo/naira/index.html → demo/nda/index.html
- `Beauty boutique (hair, nails, brows, Valencia centre) preview landing page` --implements--> `Local-business preview landing page template`  [INFERRED]
  demo/boutique/index.html → demo/autorepair/index.html
- `Kostanda Beauty (aesthetic medicine clinic, Valencia) preview landing page` --implements--> `Local-business preview landing page template`  [INFERRED]
  demo/kostanda/index.html → demo/autorepair/index.html
- `MAVKA Beauty Studio (Russian manicure, pedicure, brows) preview landing page` --implements--> `Local-business preview landing page template`  [INFERRED]
  demo/mavka/index.html → demo/autorepair/index.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Valencia beauty-salon preview sites (theme-beauty)** — demo_boutique_index_landing_page, demo_mavka_index_landing_page, demo_naira_index_landing_page, demo_nda_index_landing_page, demo_nmr_index_landing_page, demo_boutique_index_theme_beauty [INFERRED 0.95]
- **Valencia car-workshop preview sites (theme-auto)** — demo_autorepair_index_landing_page, demo_taller24_index_landing_page, demo_autorepair_index_theme_auto [INFERRED 0.95]
- **Audio-reactive pipeline: demos/reel -> analyser -> cosmic web** — voidweb_index_ensureaudio, voidweb_index_route, voidweb_index_audiolevel, voidweb_index_step, voidweb_index_render, voidweb_index_settint [EXTRACTED 1.00]
- **Monetization funnel: paid plugin, launch sale, free loops, custom plugins, tracked clicks** — voidweb_index_gumroad_checkout, voidweb_index_launch_sale, voidweb_index_free_loops, voidweb_index_custom_plugin_offer, voidweb_index_goatcounter_stats [INFERRED 0.85]
- **Pixel-font text rendering with localization** — voidweb_index_font, voidweb_index_pixelsvg, voidweb_index_renderpixels, voidweb_index_pxtext, voidweb_index_px_ru [EXTRACTED 1.00]
- **VOIDWEB advertised feature set** — voidweb_assets_og_80_synths, voidweb_assets_og_melody_drum_generator, voidweb_assets_og_vst3_au_formats [EXTRACTED 1.00]
- **Generative music control surface** — voidweb_assets_plugin_poster_macro_knobs, voidweb_assets_plugin_poster_oracle_generator, voidweb_assets_plugin_poster_pattern_lanes, voidweb_assets_plugin_poster_preset_browser [INFERRED 0.75]
- **Key-aware pattern generation workflow** — voidweb_assets_reel_poster_oracle_generator, voidweb_assets_reel_poster_pattern_slots, voidweb_assets_reel_poster_chord_scale_controls, voidweb_assets_reel_poster_wav_export [INFERRED 0.75]
- **Generative sequencing flow: harmony settings feed Oracle which fills pattern slots** — voidweb_assets_shots_astral_harmony_controls, voidweb_assets_shots_astral_oracle_generator, voidweb_assets_shots_astral_pattern_slots [INFERRED 0.75]
- **VOIDWEB generative composition controls** — voidweb_assets_shots_beat_oracle_generator, voidweb_assets_shots_beat_track_slots, voidweb_assets_shots_beat_scale_tempo, voidweb_assets_shots_beat_harmony_toggles [INFERRED 0.75]
- **Five VoidWeb factory preset categories** — voidweb_assets_shots_browser_category_drift, voidweb_assets_shots_browser_category_astral, voidweb_assets_shots_browser_category_void, voidweb_assets_shots_browser_category_spirit, voidweb_assets_shots_browser_category_signal [EXTRACTED 1.00]
- **VOIDWEB generative music flow: harmony -> oracle -> tracks -> visualizer** — voidweb_assets_shots_drift_harmony_controls, voidweb_assets_shots_drift_oracle_generator, voidweb_assets_shots_drift_pattern_tracks, voidweb_assets_shots_drift_constellation_visualizer [INFERRED 0.75]
- **VOIDWEB generative music performance UI** — voidweb_assets_shots_signal_preset_browser, voidweb_assets_shots_signal_macro_knobs, voidweb_assets_shots_signal_oracle_pattern_generator, voidweb_assets_shots_signal_pattern_slots [INFERRED 0.85]
- **VOIDWEB generative music control surface** — voidweb_assets_shots_spirit_macro_knobs, voidweb_assets_shots_spirit_oracle_sequencer, voidweb_assets_shots_spirit_pattern_lanes, voidweb_assets_shots_spirit_preset_browser [INFERRED 0.85]
- **VOIDWEB generative music control surface** — voidweb_assets_shots_void_harmony_toggles, voidweb_assets_shots_void_oracle, voidweb_assets_shots_void_track_slots, voidweb_assets_shots_void_macro_knobs [INFERRED 0.85]

## Communities (15 total, 0 thin omitted)

### Community 0 - "VOIDWEB Page Copy & Audio"
Cohesion: 0.12
Nodes (22): buildCopy(), DEMOS, ensureAudio(), Five synth worlds (DRIFT, ASTRAL, VOID, SPIRIT, SIGNAL), FONT (5x7 pixel font glyph table incl. Cyrillic), GoatCounter cookieless analytics, EN/RU localization (T dictionary, PX_RU), ORACLE melody + 808 drum generator (+14 more)

### Community 1 - "Local Business Demo Pages"
Cohesion: 0.28
Nodes (14): i18n language switcher script (data-es/data-en/data-ru, localStorage demo-lang), Auto Repair (car workshop, Jesús, Valencia) preview landing page, theme-auto (dark, Oswald, amber accent), Today-row opening hours highlight, Beauty boutique (hair, nails, brows, Valencia centre) preview landing page, theme-beauty (warm cream, Cormorant Garamond, terracotta accent), Kostanda Beauty (aesthetic medicine clinic, Valencia) preview landing page, theme-clinic (green, Playfair Display) (+6 more)

### Community 2 - "Reel Poster (Drums + 808)"
Cohesion: 0.22
Nodes (11): VOIDWEB Reel Poster (Drums + 808), Chord / Scale Lock / Follow Controls, Constellation Node Graph Visualizer, Drums + 808 Feature (Slides, Rolls, In Key), Macro Knobs (Dark, Space, Drift, Dust, Glow, Pump, Vol), Oracle Pattern Generator, Orbital Bell Preset (Astral bank), Pattern Slots A-E (Rain, Orbit, Omen, Haze, Drum) (+3 more)

### Community 3 - "Background Web Animation"
Cohesion: 0.18
Nodes (8): addLine() (Bresenham), audioLevel(), burst(), frame() (32 fps loop), makeQuiet() (fade web under text zones), node(), render() (Bayer-dithered web), step()

### Community 4 - "Preset Browser Shot"
Cohesion: 0.20
Nodes (9): VoidWeb Preset Browser Screenshot, Ashen Halo (selected preset), Astral Preset Category, Drift Preset Category, Signal Preset Category, Spirit Preset Category, Void Preset Category, Factory / User Preset Banks (+1 more)

### Community 5 - "Void Preset Shot"
Cohesion: 0.31
Nodes (9): Graph Stats Readout (NODES 038, LINKS 049, SIGNAL -18.5 dB), Harmony Toggles (CHORD OFF, SCALE LOCK, FOLLOW), Header Bar (VOIDWEB 2.2, AUTO, VIS, D Minor, 140 BPM), Macro Knobs (DARK, SPACE, DRIFT, DUST, GLOW, PUMP, VOL), ORACLE Pattern Generator (KEY D, LEN 4, GEN/MUT/SAVE/WAV), Preset Selector (VOID world, COLLAPSE 28/80, DICE/STORE), VOIDWEB 2.2 'Void' Screenshot (Preset 28/80 COLLAPSE), Track Slots A-E (PULSE, HAZE, OMEN, ORBIT, DRUM) (+1 more)

### Community 6 - "Astral Preset Shot"
Cohesion: 0.31
Nodes (9): VOIDWEB Astral Screenshot (Stardrops preset), Astral Preset Bank (20/80, Stardrops), Constellation Node-Link Visualizer (140 nodes, 204 links), Dice Randomizer and Store Preset Actions, Harmony Controls (Chord, Scale Lock, Follow; D Minor 140 BPM), Macro Knobs (Dark, Space, Drift, Dust, Glow, Pump, Vol), Oracle Pattern Generator (Gen, Mut, Save, Wav), Pattern Slots A-E (Rain, Orbit, Omen, Haze, Drum) (+1 more)

### Community 7 - "Plugin Poster"
Cohesion: 0.29
Nodes (8): VOIDWEB 2.2 Plugin Poster (UI screenshot), Astral - The Stargazer (pixel mascot character), Macro Knobs (Dark, Space, Drift, Dust, Glow, Pump, Vol), Node Network Visualizer (nodes/links/signal), Oracle Pattern Generator, Pattern Lanes A-E (Rain, Orbit, Omen, Haze, Drum), Preset Browser (Comet Tail, Astral bank 14/80), VOIDWEB Plugin UI

### Community 8 - "Beat Preset Shot"
Cohesion: 0.39
Nodes (8): VOIDWEB 2.2 Screenshot (Orbital Bell preset), Constellation Node-Link Visualizer, Harmony Toggles (Chord Off, Scale Lock, Follow), Macro Knobs (Dark, Space, Drift, Dust, Glow, Pump, Vol), ORACLE Pattern Generator, Preset Browser (ASTRAL / Orbital Bell), Scale and Tempo Settings (D Phrygian, 140 BPM), Track Slots A-E (Rain, Orbit, Omen, Haze, Drum)

### Community 9 - "Sales Funnel & Checkout"
Cohesion: 0.29
Nodes (6): VOIDWEB landing page (index.html), Custom plugin offer (from $199), Free Loops Vol.1 lead magnet, Gumroad checkout (paid product + free loops), launchOn(), wireBuy()

### Community 10 - "Social Preview Image"
Cohesion: 0.29
Nodes (6): VOIDWEB Open Graph Social Preview Image, 80 Synth Presets, FL Studio (target DAW), Melody + Drum Generator, VOIDWEB Dark Cosmic Synth for FL Studio, VST3 / AU Plugin Formats

### Community 11 - "Drift Preset Shot"
Cohesion: 0.48
Nodes (7): VOIDWEB Drift Mode Screenshot, Constellation Node/Link Visualizer, Drift Preset 'Ashen Halo' (01/80), Harmony Controls (Chord, Scale Lock, Follow; D Minor, 140 BPM), Macro Knobs (Dark, Space, Drift, Dust, Glow, Pump, Vol), Oracle Pattern Generator (Key, Len, Gen/Mut/Save/Wav), Pattern Tracks A-E (Haze, Orbit, Omen, Rain, Drum)

### Community 12 - "Spirit Preset Shot"
Cohesion: 0.48
Nodes (7): Ghost Choir Preset (Spirit 31/80), Macro Knobs (DARK, SPACE, DRIFT, DUST, GLOW, PUMP, VOL), Node/Link Particle Visualizer (NODES 125, LINKS 184, SIGNAL dB), Oracle Pattern Generator (KEY, LEN, GEN/MUT/SAVE/WAV), Pattern Lanes A-E (HAZE, OMEN, RAIN, ORBIT, DRUM), Preset Browser (category, prev/next, DICE, STORE), VOIDWEB 2.2 Spirit Preset Screenshot (Ghost Choir)

### Community 13 - "Signal Preset Shot"
Cohesion: 0.40
Nodes (6): VOIDWEB 2.2 Signal View Screenshot, Macro Knobs (Dark, Space, Drift, Dust, Glow, Pump, Vol), Node Network Visualizer (Nodes 107 / Links 161), Oracle Pattern Generator, Pattern Slots (Omen, Orbit, Pulse, Rain, Drum), Signal Preset Browser (Woozy Lead 43/80)

### Community 14 - "Site Root & README"
Cohesion: 0.67
Nodes (3): Root redirect page to /voidweb/, FL Studio, VOIDWEB (dark cosmic synth for FL Studio)

## Knowledge Gaps
- **36 isolated node(s):** `FL Studio`, `Root redirect page to /voidweb/`, `Today-row opening hours highlight`, `theme-clinic (green, Playfair Display)`, `Custom plugin offer (from $199)` (+31 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 45 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `VOIDWEB plugin (dark cosmic synth for FL Studio, VST3/AU)` connect `VOIDWEB Page Copy & Audio` to `Sales Funnel & Checkout`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `Local-business preview landing page template` (e.g. with `Beauty boutique (hair, nails, brows, Valencia centre) preview landing page` and `Kostanda Beauty (aesthetic medicine clinic, Valencia) preview landing page`) actually correct?**
  _`Local-business preview landing page template` has 7 INFERRED edges - model-reasoned connections that need verification._
- **What connects `FL Studio`, `Root redirect page to /voidweb/`, `Today-row opening hours highlight` to the rest of the system?**
  _36 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `VOIDWEB Page Copy & Audio` be split into smaller, more focused modules?**
  _Cohesion score 0.12 - nodes in this community are weakly interconnected._
- **Why does `wireDemos()` connect `VOIDWEB Page Copy & Audio` to `Background Web Animation`?**
  _High betweenness centrality (0.032) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `i18n language switcher script (data-es/data-en/data-ru, localStorage demo-lang)` (e.g. with `Beauty boutique (hair, nails, brows, Valencia centre) preview landing page` and `Kostanda Beauty (aesthetic medicine clinic, Valencia) preview landing page`) actually correct?**
  _`i18n language switcher script (data-es/data-en/data-ru, localStorage demo-lang)` has 7 INFERRED edges - model-reasoned connections that need verification._