# hdmi_emu — HDMI display-emulator voor DDC-projecten

Emuleert wat een conventionele HDMI-monitor zou tonen als je je
Vivado-project op de FPGA draait. **Het project wordt niet aangepast**:
bronnen worden alleen gelezen, de testbench leeft in een tijdelijke map.

## Vereisten

- Vivado-installatie (gebruikt `xvlog`/`xelab`/`xsim` in batch-modus).
  Installatiepad staat in `VIVADO_BINS` bovenaan `hdmi_emu.py`.
- Python met `PIL` en `numpy`.

## Gebruik

```bash
python hdmi_emu.py --project "C:/pad/naar/je_project" [--frames 2] [--gif] [--out emu_out] [--scale 2]
```

- `--project`: Vivado-projectmap (of het `.xpr`-bestand zelf).
- `--frames N`: aantal frames om te simuleren (default 1).
- `--gif`: sla ook een animatie op (alleen bij >1 frame).
- `--timings-module` / `--pattern-module`: bij afwijkende modulenamen.
- `--set NAAM=waarde`: timing-parameter overschrijven, bv. `--set WIDTH=320`.

Output: `emu_out/emu_frame0.png` (+ `emu_anim.gif`) en een
monitor-verdict op de console (`LOCK 640x480` of `NO SIGNAL` + oorzaak).

## Videomodus (continu beeld, bv. voor games/animaties)

```bash
python hdmi_emu.py --project "C:/pad/naar/je_project" --video emu.mp4 --seconds 5 --fps 60
```

- Simuleert **elke pixelklok** (800×525 cycli per frame, niets overgeslagen)
  met de Verilator-backend: ~50 M cycli voor 2 s video in enkele minuten.
- Output: exacte 60 fps-MP4 — wat je ziet is wat de monitor toont, tot op
  de pixel (inclusief 1-klok pipeline-latency en motion shear bij snelle
  objecten, net als echte hardware).
- Echte hardware loopt op 25 MHz i.p.v. 25,2 MHz (~59,5 Hz i.p.v. 60 Hz);
  visueel identiek, alleen de frameperiode scheelt 0,8%.

## Hoe het werkt

1. Leest alle `*.v` onder `<project>/*.srcs/sources_1` (geen testbenches).
2. Haalt `WIDTH/H_FP/H_PW/H_BP/HEIGHT/V_FP/V_PW/V_BP` uit de
   `parameter`-defaults van `video_timings`.
3. Instantieert `video_timings` + `video_pattern` in een externe harness en
   dumpt per pixelklok `H V R G B HS VS DE` via XSim.
4. Reconstrueert frames exact zoals `rgb2dvi` + monitor dat doen: alle
   signalen van dezelfde klokflank samen samplen, pixel tonen als hij
   binnen het actieve venster valt én `oActive` hoog is.
5. Controleert HS/VS-periode en -positie tegen de parameters → lock-verdict.

## Wat het NIET emuleert

- De **seriële klok** (125 vs 250 MHz) en TMDS-signaalintegriteit: puur
  analoog/PLL-domein, zit niet in je RTL. Zwarte monitor + `LOCK` hier =
  vrijwel zeker een klok- of kabelprobleem op het bord.
- Kleurvolgorde richting `vid_pData` (concat-volgorde) — dat zit in het
  block design, niet in deze modules.
