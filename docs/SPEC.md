# Percolator: specification

Status: from the setup interview, 2026-11-26; milestone 1 (the skeleton) built 2026-11-26.

## What it is

Percolator is a 23-track percussion sequencer for the M-VAVE FM-1, in the spirit of the Roland TR-727, built on
Perry Cook's PhISEM physical models as implemented in the `Shakers` class of the Synthesis ToolKit (STK, Perry R.
Cook and Gary P. Scavone, https://github.com/thestk/stk). Each of STK's 23 Shakers instruments (Maraca through Tuned
Bamboo Chimes) is one track. Every track has the class's four parameters: shake energy, system decay, number of
objects and resonance frequency. They are set per track on the knobs and can be overridden per step as accents and
parameter locks. The sound comes first: a faithful port of the models, playable from the keys and MIDI. Then comes a
16-step sequencer on the white keys with modern options (accents, probability, ratchets, conditional trigs, nudge,
per-track length, swing), 16 stored patterns chained into songs, MIDI clock in and out, and a send-effects section
(delay, reverb, chorus, master filter and drive). The firmware is accessible: it speaks through the fm1-reader
screen reader, and it ships a MIDItoSpeech sidecar for IDM NYU's synthaccess. The GitHub repository publishes the
browser emulator and a web installer on GitHub Pages, as Solinaesque and Looching 2026 do.

## The 23 tracks

Track n plays STK Shakers type n − 1 and is played by key n (F3 = track 1). The short names are shown on the grid.

| # | Key | STK type | Name | Short | Resonators |
| --- | --- | --- | --- | --- | --- |
| 1 | F3 | 0 | Maraca | MAR | 1 |
| 2 | F#3 | 1 | Cabasa | CAB | 1 |
| 3 | G3 | 2 | Sekere | SEK | 1 |
| 4 | G#3 | 3 | Tambourine | TAM | 3 |
| 5 | A3 | 4 | Sleigh Bells | SLB | 5 |
| 6 | A#3 | 5 | Bamboo Chimes | BMB | 3 |
| 7 | B3 | 6 | Sand Paper | SND | 1 |
| 8 | C4 | 7 | Coke Can | COK | 5 |
| 9 | C#4 | 8 | Sticks | STX | 1 |
| 10 | D4 | 9 | Crunch | CRN | 1 |
| 11 | D#4 | 10 | Big Rocks | BRK | 1 |
| 12 | E4 | 11 | Little Rocks | LRK | 1 |
| 13 | F4 | 12 | Next Mug | MUG | 4 |
| 14 | F#4 | 13 | Penny + Mug | PNY | 7 |
| 15 | G4 | 14 | Nickel + Mug | NKL | 7 |
| 16 | G#4 | 15 | Dime + Mug | DIM | 7 |
| 17 | A4 | 16 | Quarter + Mug | QTR | 7 |
| 18 | A#4 | 17 | Franc + Mug | FRC | 7 |
| 19 | B4 | 18 | Peso + Mug | PES | 7 |
| 20 | C5 | 19 | Guiro | GUI | 2 (ratchet) |
| 21 | C#5 | 20 | Wrench | WRN | 2 (ratchet) |
| 22 | D5 | 21 | Water Drops | WTR | 3 (sweeping) |
| 23 | D#5 | 22 | Tuned Bamboo Chimes | ANG | 7 |

The keys above the pads: E5 MUTE and F5 SOLO (PAD mode, held + a pad), F#5 ACCENT; G5 nothing (in STEP mode it is
step 16). In STEP mode the black keys play nothing and are function keys: C#5 MUTE, D#5 SOLO, F#5 ACCENT.

## Controls

Two modes, toggled by SEQ: **PAD mode** (the 23 keys F3..D#5 are pads) and **STEP mode** (the 16 white keys are the
steps and nothing else; the black keys are function keys). The SONG screen is HOME's third view (HOME on HOME cycles
GRID → TRACK → SONG).

### Keys

| Control | PLAY mode | STEP mode |
| --- | --- | --- |
| Keys 1..23 (F3..D#5) | play track n (fixed energy, or ACCENT energy while F#5 held); also select that track for the knobs; while REC and running, record the hit on the nearest step (quantized) | white keys (the 16 white keys F3..G5, left to right) = steps 1..16 of the selected track: tap toggles the trig; hold + encoders edits the step (below). Black keys play nothing (function keys, below) |
| EDIT held + any key 1..23 | select that track (no sound) | select that track (no sound) |
| E5 (MUTE) held + pad | toggle that track's mute | E5 is step 14, nothing else |
| F5 (SOLO) held + pad | toggle that track's solo (several tracks can be soloed) | F5 is step 15, nothing else |
| C#5 | pad: track 21 (Wrench) | MUTE: toggle the selected track's mute (C#5 lit while muted) |
| D#5 | pad: track 23 (Tuned Bamboo Chimes) | SOLO: toggle the selected track's solo (D#5 lit while soloed) |
| F#5 (ACCENT) held | pads and recorded hits are accented | ACCENT: held + tap a step key = trig with accent (or toggles the accent of a set trig) |
| G5 | nothing | step 16, nothing else |
| the other black keys | pads | nothing (free for later functions) |

White keys in STEP mode are only ever steps (G5 opened the SONG screen until 2026-11-26: confusing as the last step;
the SONG screen moved to HOME, mute / solo in STEP mode to C#5 / D#5). Mute and solo are also on the TRACK 2 page
(ENV twice).

MUTE and SOLO count as held only when they went down before the pad (a chord or a forearm across the keys that
includes E5 / F5 toggles nothing: found on the unit, where a forearm soloed tracks and silenced the sequence).
PAD mode: E5 held, then F5 (or F5, then E5) turns every mute and solo off; STEP mode: C#5 held, then D#5 (or the
other way). The state is always visible: the header
shows SOLO (any track soloed) or MUTE (any muted); the footer and the TRACK view say MUTED, SOLO or
"SILENT: SOLO ON" for the selected track, and its trigs are drawn dim in both views.

### Holding a step (STEP mode)

| Control while a step key is held | Effect on that step |
| --- | --- |
| KNOB 1..4 | parameter locks: energy, decay, objects, resonance frequency (turned all the way to the left, past 0, back to "--" = no lock; EDIT clears all four at once). Turning a step off and on keeps its locks |
| SELECT | probability 0..100 % (steps of 5) |
| ALGORITHM | ratchet 1..4 (and the ratchet ramp: flat, up, down) |
| PRESETS | condition: always, 1:2, 2:2, 1:3, 2:3, 3:3, 1:4 .. 4:4, FILL, NOT FILL, FIRST, NOT FIRST |
| OCT− / OCT+ (tap) | nudge −/+ 1/12 of a step (−5..+5) |
| EDIT (press) | clear every lock of that step (its trig and other settings stay) |
| F#5 (ACCENT) tapped | toggle that step's accent |
| Two step keys held | the second copies the first step's settings (a later convenience, milestone 9) |

### Buttons

| Button | Action |
| --- | --- |
| PLAY | start / stop; held + PLAY again within 0.3 s (double tap) = restart from step 1 |
| REC | live record on / off (pads into the current pattern while running, quantized; with nudge from the timing once nudge exists) |
| SEQ | PLAY mode ↔ STEP mode |
| EDIT | held: the next key selects a track; held + SAVE twice within 2.5 s = clear the selected track's steps |
| HOME | the main screen; pressed again on it, cycles GRID (all tracks) → TRACK (selected track zoomed) → SONG → GRID. Held 0.5 s within 3 s of power-on: MIDI ONLY (see *USB audio*) |
| SAVE | the SAVE screen: save the pattern / kit / song to a slot (PRESETS picks the slot, SAVE confirms, HOME cancels) |
| FX | the FX page(s) |
| ENV | the selected track's pages, in turn: SOUND (its four parameters), TRACK (mix), TRACK 2 (length, divide, mute, solo) |
| LFO | the RANDOM page |
| SCL | the TIME page |
| GLO | the GLOBAL page |
| ARP | held: FILL (FILL conditions true while held); held + pad: note repeat of that pad at the ARP rate (TIME page) |
| OCT− / OCT+ | previous / next pattern, queued to the end of the current pattern while running (immediate when stopped). Held together 5 s: the platform's recovery (taken) |

### Encoders

| Encoder | On HOME (GRID / TRACK) | On a page |
| --- | --- | --- |
| SELECT | scroll the selected track (1..23) | move between the pages |
| ALGORITHM | tempo 40..240 BPM, 1 BPM a detent (the pattern stores half BPM: room for a finer control later) | as HOME |
| PRESETS | pattern select (1..16), queued while running (a song playing gives way: SONG OFF) | as HOME (on SAVE: the slot) |
| EDIT held + PRESETS | the kit (K1..K4), at once: all four are kept in RAM, edits survive switching until power-off | as HOME |
| KNOB 1..4 | the selected track's energy, decay, objects, resonance frequency | the page's four parameters |

## Screens

All 240 × 240 in the kit's AMBER palette (dark brown-black background, cream text, amber theme, cyan accent; its
contrast is checked by `tools/gen_ui_palettes.py`): trigs in the selection amber, accented trigs in the brighter
theme amber, the playhead and the sounding marks cyan, muted tracks dim. Steps with a lock in magenta (#D648BA, the
complement of the amber and the cyan; accented #FF80E8), in both the GRID and the TRACK view; locks on a step that is
off show as a magenta stub (GRID) or a magenta edge (TRACK). The white dot marks probability, ratchet or a condition. Lazy drawing: each screen area has a
signature of what it shows and redraws only what changed; the GRID's playhead and sounding marks are sent cell by
cell (a 16th changes ~4 KB of pixels, not the ~90 KB grid). A 1.2 s splash at power-on shows the name (its letters
yellow, cyan, magenta in turn: the theme, the playhead's and the locks' colours), the version and the STK / Perry
Cook credit.

### HOME: GRID

- Header (top 20 px): pattern number (P01..P16), the kit (K1..K4), then the song playing and its entry of how many
  ("S2 3/8", cyan) or the queued pattern (blinking); the tempo ("EXT" and the clock's when following); STEP, SOLO /
  MUTE, FILL, REC, RUN / STOP; the CPU meter in its bottom rule.
- Grid (23 rows × 16 columns, 8 px per row): a 12 px name does not fit an 8 px row, so the names go in pairs: the
  even track's name at the left and the odd track's at the right, both centred on the pair of rows (MAR left / CAB
  right on rows 1-2, and so on). Trigs amber, accented trigs brighter, steps with locks / probability / ratchets /
  conditions marked by a small dot, steps beyond the track's length blank. A cyan playhead per track (lengths
  differ), shown while running. A cyan mark left of a row while the track sounds. The selected track's row tinted and
  its name cyan; muted (or not soloed) rows dim; soloed names in the theme colour.
- Footer: the selected track's full name and its four values (E D O F).

### HOME: TRACK

The selected track zoomed: its name and STK type, 16 large step cells with all per-step data drawn (accent,
probability as a bar, ratchet count, condition as text, nudge as an offset, lock markers). While a step is held, its
values are shown in full. A level meter strip of all 23 tracks along the bottom.

### SOUND page (ENV, first)

The selected track's ENERGY, DECAY, OBJECTS and FREQ (0..127), large, with bars: KNOB 1..4 set them (as on HOME,
where they are only the footer's small line). Its title names the track ("SOUND PES"). Added on request 2026-11-26.

### TRACK page (ENV, second)

The selected track: LEVEL (0..100), PAN (L50..CENTER..R50). (Its DELAY / REVERB SEND rows went in milestone 9: the
effects are one chain on the whole mix.) TRACK 2: LENGTH (1..16), CLOCK DIVIDE (1/1, 1/2, 1/4, 2/1...), MUTE, SOLO.

### TIME page (SCL)

TEMPO, SWING (50..75 %), ACCENT amount (0..100: how much an accent adds to energy, and to the locked values), ARP
(note repeat) rate (1/8, 1/16, 1/32, 1/16T).

### RANDOM page (LFO)

HUMANIZE timing (0..10 ms), HUMANIZE energy (0..30 %), CHANCE BIAS (−50..+50 %: added to every step whose
probability is below 100 %; plain trigs stay solid; live since milestone 5), and RANDOMIZE (randomize the selected
track's trigs, with a DENSITY on KNOB 4). Details may change in the milestone.

### FX pages (FX)

In the chain's order (FX cycles them): FX 1 FILTER: FILTER (one knob: LOW-PASS n / OFF in the middle / HIGH-PASS n),
RESONANCE, DRIVE, POSITION (PRE: filter and drive first in the chain; POST: after the reverb). FX 2 CHORUS: DEPTH,
RATE. FX 3 DELAY: TIME (1/32, 1/16, 1/16D, 1/8, 1/8D, 1/4, 1/4D, 1/2 of the tempo), FEEDBACK (0..95 %), TONE, LEVEL.
FX 4 REVERB: SIZE, DAMPING, LEVEL, and MASTER (the kit's output level). All are the kit's.

### GLOBAL page (GLO)

GLOBAL 3: KIT FOLLOWS PATTERN (on / off, default on), FACTORY RESTORE (SAVE: see "What is stored"), OUTPUT
(INTERNAL / USB / BOTH, default BOTH) and SCREEN OUT (on / off, default off): see *USB audio*. Leaving GLOBAL 3 keeps
what changed, as GLOBAL and GLOBAL 2 do.
GLOBAL: MIDI channel (1..16, OMNI), base note (default 53 = F3), CLOCK source (INT / EXT / AUTO), TRS MIDI IN (on / off,
default on); GLOBAL 2: CLOCK OUT (on / off), MIDI OUT (on / off: notes, CCs, Program Change), and the CPU meter (read-only rows): CPU LOAD, the
audio ISR's average share of its 2.9 ms half (the platform's `audio_cpu_q8`, ~93 ms), and CPU PEAK, the worst single
half in the last 2..4 s (`audio_max_us`: what decides a crackle), with LATE n when halves have missed their deadline
since power-on (`felucca_dbg.late`: audible glitches). HOME's header rule is the same meter, always visible: the
average as a fill, the peak as a tick, cyan, red from 80 % or after a late half. (The emulator shows 0: it does not
measure; the screen-reader status comes with milestone 10.)

### SAVE

The thing to save (PATTERN / KIT / SONG), the slot (1..16, 1..4, 1..4) and whether it is used; SAVE again confirms,
HOME cancels. A message confirms "PATTERN 05 SAVED".

### SONG (HOME's third view)

A list of the selected song's chain (up to 64 entries of pattern + repeats 1..16), the selected entry highlighted.
SELECT moves through the entries (the last position, END, adds an entry with PRESETS), PRESETS sets the entry's
pattern, KNOB 1 its repeats, KNOB 2 right inserts a copy / left deletes, KNOB 3 LOOP or ONCE, KNOB 4 the song (1..4);
PLAY plays the song from the selected entry (or from the first when END is selected), and again stops it; the
header shows PLAYING and a cyan mark on the entry playing. An empty song says so. Following a MIDI clock, PLAY arms
the song (ARMED) and the master's start begins it.

### Messages

A one-line overlay for 1.5 s: saves, pattern queued, clock source changes, "SOON" for features not yet built.

## Sound

- **Engine:** a port of STK's `Shakers` (PhISEM: a stochastic collision process exciting noise into a bank of
  two-pole resonators, with the per-instrument system decay, sound decay, gain, number of objects, resonance
  frequencies, radii and gains and frequency variation, the equalization zeros, the ratchet mode of Guiro and Wrench
  and the sweeping resonators of Water Drops), with STK's per-instrument tables. Integer (Q15 / Q31) or the FPU
  (`FM1_FPU`), whichever measures faster with the same sound; the port is checked against STK itself (built on the
  host in the tests) for spectrum and decay of every instrument.
- **Voices:** 23 tracks, one model each, each always the same instrument. A retrigger adds energy to the running
  model (as STK's `noteOn`: 0.1 × amplitude, capped at 1). One deliberate difference: STK stops ticking the
  resonators when the energy falls below 0.001, which cuts a ringing coin; here they ring out, and the voice goes idle
  (its state zeroed: exact silence) only when everything is near zero. The resonators' feedback rounds towards zero
  (a floor left a DC limit cycle in the low resonances, Crunch and Water Drops, found by the tests). A track whose
  energy and filter state have fallen below a threshold is idle and costs nothing. If the worst case (all 23 ringing,
  84 resonators) does not fit the audio ISR, a cap on simultaneously sounding tracks is added (the quietest is
  released), set from measurements.
- **The full model (milestone 2):** every resonance with its gain; the frequency variation at each collision
  (Tambourine's jingles, Sleigh Bells, Bamboo Chimes, the Rocks); Tuned Bamboo Chimes excite one of seven tubes per
  collision; Guiro and Wrench are STK's ratchet; Water Drops are STK's drops (three resonances around the second base
  frequency, sweeping upwards while their gain decays). Further deliberate differences from STK: FREQ also moves the
  varied and the sweeping frequencies (STK recomputes them from the base frequencies, so its control is undone at the
  next collision); every Water hit starts with a drop (STK's drop chance while a hit's energy lasts, ~25 ms, leaves
  two hits in three silent); Guiro and Wrench: DECAY sets the scrape, 1..8 ratchet sweeps a hit (64: 4; STK adds one
  sweep per noteOn and spends it at once, as it expects CC 2 scraping), and the hit's amplitude scales the scrape
  (STK ignores it); they use no system decay (STK sets none for them).
- **Checked against STK itself:** `tests/stk/` holds STK's Shakers source, unmodified; the suite builds it and compares
  every instrument at its defaults and with DECAY, OBJECTS and FREQ moved (32 hits each): the spectrum's centroid
  within 15 %, the decay time within 25 %, the level within 3 dB. Shown but not compared where the port differs on
  purpose (FREQ on varied frequencies; Water's decay, colour and level, which STK cuts at ~25 ms while a drop is still
  building; the coins at low DECAY, which STK cuts while they still ring). Holds on macOS and Linux (CI).
- **Parameters per track (0..127, as STK's controls):** ENERGY (shake energy per hit; STK CC 2), DECAY (system
  decay; CC 11), OBJECTS (number of objects; CC 4), FREQ (resonance frequency ×4^(v/128 − 0.5); CC 1). STK's code
  maps CC 11 to the system decay and CC 4 to the number of objects (`__SK_ShakerDamping_`, `__SK_ShakerNumObjects_`);
  its class comment says the reverse. Found by the reference test; Percolator follows the code. Defaults are
  STK's per-instrument baselines (64 = the instrument's own values; energy default from STK's examples).
- **Accent:** an accented hit adds the ACCENT amount to the hit's energy (up to a full hit's energy at 100 %), and
  moves each locked DECAY / OBJECTS / FREQ value towards 127 by ACCENT % (ACCENT 50: a DECAY lock of 40 plays as 83).
- **Locks:** a step's locks shape the sound it hits for as long as that sound rings (a knob turned meanwhile does
  not change a locked parameter, but does change the unlocked ones); the track's next hit without locks plays the
  knobs again. Pads and MIDI notes always play the knobs (the kit). An ENERGY lock sets the hit's amplitude.
- **Mix:** per track level and pan, then the effects chain, the MASTER level and the soft limit. Pan is a balance law (centre: both channels at the track's level; towards a side the other
  channel falls to zero). After the MASTER level (FX 3) and the MASTER pot, a soft limit: straight up to -6 dBFS
  (where a busy pattern peaks at the defaults), then a quadratic knee into full scale (slope 0 at +3.5 dB over), so
  overload bends instead of clipping: everything at maximum (every level 100, MASTER 100, the pot full, accents on
  every 16th of all 23 tracks) reaches full scale in 0.07 % of samples (a hard clip: 1.2 %).
- **Effects (milestone 9, `firmware/app/fx.c`, float on the FPU):** one chain on the whole mix, in this order (chosen
  2026-11-26): [filter → drive if POSITION PRE] → chorus → delay → reverb → [filter → drive if POST] → MASTER → the
  soft limit. Delay and reverb are inserts: LEVEL adds the effect, the dry signal passes at full level; the delay's
  echoes go into the reverb. No per-track sends.
  - filter: a resonant state-variable filter (TPT form), one knob from an 18 kHz-to-~200 Hz low-pass through off to
    a 20 Hz-to-~5 kHz high-pass; drive: a smooth (tanh-like) saturation, gain 1..10, full scale kept full scale.
  - chorus: each side a short line read at a swept delay (8 ms ± up to 3 ms), the sides 90° apart; DEPTH sets depth
    and mix together, RATE 0.1..5 Hz.
  - delay: ping-pong (the mix's mono sum into the left line, each repeat crossing sides), TIME in note values of the
    tempo (the external clock's while following one), at most ~1 s (int16 lines, 176 KB of pool: the longest values
    shorten at slow tempos), a time change glides (~110 ms), FEEDBACK with a TONE low-pass in the loop.
  - reverb: a short room (chosen 2026-11-26): four lines of 25..40 ms behind two allpasses, Hadamard-mixed, damped;
    SIZE ~0.2 s..1.4 s to −60 dB.
  - Off costs nothing (the chain is skipped when every effect is off); every tail ends in exact silence; app_audio_stop
    silences them at once. A fresh kit has every effect off.
- **No audio input** (the FM-1 has none).

## Timing and sequencing

- A sample-counting clock in the audio ISR: 4 ticks per 16th (MIDI's 24 PPQN in milestone 7); tempo 40..240 BPM.
- **Pattern:** 23 tracks × 16 steps. Per track: length 1..16, clock divide (1/1 16ths, 1/2 8ths, 1/4, 1/8, 2/1
  32nds, 4/1 64ths: a step every 4, 8, 16, 32, 2, 1 ticks), mute, solo (mute / solo are performance state, also
  saved with the pattern). Per step: trig, accent, probability, ratchet (1..4 with a ramp, spread over the track's
  step), condition, nudge (−5..+5 twelfths of a 16th: a fixed time on every divide), four locks (or none).
- **Conditions** count each track's loops (its length at its divide) from PLAY or from the last pattern change
  (where the tracks restart from step 1): A:B plays on loop A of every B; FIRST only the first loop, NOT FIRST the
  others; FILL while ARP is held, NOT FILL while it is not. Decided with the probability when the step is due.
- **Nudge** without latency: a step nudged early is decided half a 16th ahead and scheduled; every other step plays
  the moment it is due (a step 1 nudged early plays at once at PLAY, early from the next loop on).
- **Swing** 50..75 % (TIME page, per pattern): every second step of a pair is late by (SWING − 50) / 50 of a step
  (66 %: a triplet feel, 75 %: dotted), on tracks at 16ths or slower (not on 32nds and 64ths).
- **Note repeat:** ARP held + a pad held repeats the pad at REPEAT RATE (TIME page: 1/8, 1/16, 1/32, 1/16T) until
  either is let go, running or stopped; recorded while REC runs (rolls).
- **Live record** (REC while running): pad hits go to the nearest step of the pressed track; accent from F#5. A hit
  recorded ahead of the playhead (nearer the next 16th) is heard as the pad and skipped once when the playhead gets
  there (no double hit); the next pass plays it.
- **Pattern change** queued to the end of the pattern (the longest track's 16 steps) while running.
- **Songs:** 4 songs of up to 64 entries (pattern 1..16, repeats 1..16); song playback follows the chain, each
  entry's pattern for its repeats (bars of 16 16ths), changing at the bar line like a queued pattern (its tracks from
  step 1, its loops from FIRST), and stops (sending FC with CLOCK OUT) or loops at the end (LOOP / ONCE, per song).
  Playback goes on with the SONG screen closed; PLAY anywhere stops it; a pattern chosen by hand ends song mode and
  plays on; the master's stop ends it too.
- **MIDI clock** (GLOBAL: CLOCK INT / EXT / AUTO; GLOBAL 2: CLOCK OUT):
  - EXT follows 24 PPQN in (USB or TRS): the tempo is the smoothed interval between clocks (~16 clocks), and the
    sequencer runs smoothly at it but locked: each clock grants one clock's worth of time, so it never runs more than
    a clock ahead (a paused clock pauses the steps) and catches up at once if it falls behind. Swing, nudge, ratchets
    and note repeat follow the clock's tempo; the header shows "EXT" and that tempo. FA starts from step 1, FC stops,
    FB continues from the next 16th (or from a song position pointer, F2, in 16ths). The FM-1's PLAY does not start
    while following ("CLOCK EXT: THE MASTER PLAYS"). An interval longer than 1/4 s (a pause) is not measured; until
    two clocks have been, the pattern's tempo runs.
  - AUTO is EXT while a clock has arrived in the last half second, INT otherwise.
  - INT with CLOCK OUT on sends 24 PPQN over USB all the time (a slave always knows the tempo), FA at PLAY (and a
    clock at once), FC at stop. Nothing is sent while following (no loops).

## What is stored

The store has 36 records of 4 KB, `APP_ID` per firmware. All 32 patterns and the 12 kits are also kept in RAM (the
pool: 371 KB of 391 KB with the delay's lines): changing patterns is a pointer swap at the bar line in the audio ISR
(no flash read while playing), and edits survive changing patterns until power-off; SAVE writes the shown pattern
(or kit, or the songs) to flash, and "save as" another slot copies it there and plays from that slot.

| Record (slot) | Count | Contents |
| --- | --- | --- |
| Settings (0) | 1 | global pages, last pattern / kit / song, screen choices, KIT FOLLOWS PATTERN, OUTPUT, SCREEN OUT (appended; an older record: BOTH, off) |
| Patterns (1..32) | 32 | 23 tracks × 16 steps × ~7 bytes (trig / accent / condition, probability, ratchet + nudge, 4 locks) ≈ 2.6 KB, per-track length, divide, mute, solo, the pattern's tempo and swing, and (appended 2026-11-27) the kit saved with it |
| Kits (33) | 12 in one record | each kit in a fixed 256-byte stride (a kit that grows keeps every kit in place) and a mask of the kits saved; per track the four parameters, level, pan; the FX settings. Kept in RAM as stored, so saving one kit never stores another's unsaved edits |
| Songs (34) | 8 in one record | up to 64 × (pattern, repeats), loop flag |

35 of 36 records. Damaged or foreign records are ignored; every value is range-checked on load.

**Factory content** (`tools/gen_factory.py`, in the firmware, not in the store): a slot with no saved record plays
the factory version, so a fresh unit is full and saving over a factory slot is an edit:

| Style | Kits | Patterns (each with its kit) | Song |
| --- | --- | --- | --- |
| Hand percussion | K1 STUDIO, K2 CLUB | P01 SAMBA, P02 SON CLAVE, P03 AFRICAN BELL (12 steps), P04 TAMB SOUL, P05 BOSSA, P06 SHUFFLE | S1 HAND TOUR |
| Ambient | K3 RAIN ROOM, K4 GLASS GARDEN | P07 RAIN, P08 GLASS GARDEN, P09 TIDE (5 / 7 / 11 / 13 / 9 steps), P10 NIGHT BUGS, P11 MONSOON, P12 WIND CHIMES | S2 AMBIENT TOUR |
| Metal and industrial | K5 WORKSHOP, K6 FOUNDRY | P13 WORKSHOP, P14 COINS (a melody of FREQ locks), P15 SHOP FLOOR, P16 CLANK, P17 PIPES (a FREQ-lock bass line), P18 MACHINE | S3 METAL TOUR |
| Generative | K7 CLOCKWORK, K8 DRIFT | P19 POLYMETER (5:7:11:13), P20 PROB FIELD, P21 CONDITIONS, P22 TICK DRIFT, P23 FIBONACCI (2:3:5:8:13), P24 EUCLID (3:8, 5:8, 5:12, 7:16) | S4 GENERATIVE TOUR |

P25..P32 are blank, K9..K12 the default kit, S5..S8 blank. Each tour plays its style's six patterns twice each.
**Names** (patterns and kits, appended to their records 2026-11-27): at most 12 characters of A-Z 0-9 space - . / #;
the factory set's are its own, a blank slot has none. Shown in the HOME header after the pattern's number (cut to
~80 px; the tempo gives way first), in the messages of PRESETS ("NEXT P07 RAIN") and EDIT + PRESETS ("KIT K3 RAIN
ROOM"), and in the SONG screen's entries. Named on the SAVE screen: the name of what is saved, or a suggestion
("PATTERN 26", "KIT 9", following the slot until edited), in twelve cells; KNOB 1 the cursor, KNOB 2 the letter;
end spaces trimmed on saving. A stored name is checked on load (cut at its first character outside the set). Each pattern rendered for two bars with its kit peaks
between −5 and −15 dBFS and leaves the soft limit almost idle (a test). **Kit link:** saving a pattern stores the kit
in use; when a pattern starts (chosen, queued, reached in a song) its kit comes with it at the bar line, if it has one
and KIT FOLLOWS PATTERN (GLOBAL 3) is on. **FACTORY RESTORE** (GLOBAL 3, SAVE, then SAVE to confirm, any other
button cancels): playback stops, every record is erased (one a frame, the screen counting), and the factory set
comes back. **The old layout** (before 2026-11-27: 16 patterns, 4 kits in slots 17..20, 4 songs in 21) is read once:
P01..P16 stay where they were, the 4 kits move into K1..K4 and the songs into S1..S4, written at once into the new
records (a pattern saved later into P17..P21 replaces the old records there).

## MIDI

- **In (USB and TRS; TRS MIDI IN on by default; the platform always listens on TRS, the GLOBAL switch makes the app
  ignore what comes from it):** notes on the chosen channel: base note + 0..22 trigger tracks
  1..23 (default base 53, the FM-1's own keys F3..D#5), velocity → energy; CC 2 / 11 / 4 / 1 set the selected
  track's (or, with a per-track channel mode later, a track's) energy, decay, objects, frequency (STK's numbers);
  MIDI clock, start, stop, continue and song position as the clock source says (Timing, "MIDI clock"). Note-offs are ignored
  (the models decay on their own), but an all-notes-off / all-sound-off (CC 123 / 120) silences every track.
- **Out (USB only):** clock, start and stop when INT and CLOCK OUT is on; every played trig and pad as a
  note (base note + track, velocity from energy, a short note-off after) when MIDI OUT is on (named NOTES OUT until
  2026-11-27); with it, the selected track's four sounds as CC 2 / 11 / 4 / 1 when a knob (or the SOUND page) changes
  them, and the pattern starting as Program Change 0..31. A change of track or kit sends nothing (no burst); what
  came in as a CC is not sent back. Sent from the audio ISR (the platform's MIDI out queue is the ISR's).
- **Screen reader (fm1-reader, built 2026-11-27):** the FM-1 speaks through the fm1-reader screen reader
  (https://charlesvestal.github.io/fm1-reader/, protocol version 1), as in Solinaesque: USB-MIDI SysEx
  `F0 7D 53 52 <cmd> ... F7`; silent until a reader's HELLO (every 2 s; silent again 5 s after the last, or on BYE);
  the HELLO answer names the firmware ("PERCOLATOR v0.1"; an empty words link: it speaks in full words); SAY messages
  (ASCII, at most 160 characters: the platform's SysEx queue holds 64 packets; a longer readout goes in parts) with
  NOW for what the player caused and KEEP for warnings; WHERE (and the first HELLO) reads the whole screen. What is
  said (`speak.c`):
  - GRID: "grid. pattern 1, samba. kit 1, studio. 104 beats per minute, stopped. track 1, maraca. energy 100, decay
    64, objects 64, frequency 64." TRACK view: the track, its length and "steps on: 1 accent, 5, 9 locked".
  - a track picked (SELECT, EDIT + key): "track 9, sticks" (muted / solo) and its sounds or steps; a knob, once it
    settles (120 ms, at least every ~500 ms while turning): "decay 80"; the tempo: "108 beats per minute".
  - STEP mode: a step key tapped: "step 5 on" / "off" / "accent"; held: "step 5, on, chance 100 percent, ratchet 2
    up, condition 1 of 2, nudge late 2, energy lock 80", then each edit ("energy lock 90", "condition fill").
  - patterns: the PRESETS message ("next pattern 7 rain"); a pattern starting while playing (a queue at the bar
    line, a song): "pattern 7, rain", with the kit it brought; "playing", "stopped", "following MIDI clock".
  - pages: the name and the values ("effects 3, delay page. time dotted eighth notes, feedback 50 percent, ...");
    note values, clock divides ("half speed"), pan ("left 12"), notes ("C sharp 3") in words.
  - SAVE: what, the slot, what it replaces, the name and how to edit it; each edit ("position 2, letter L", "kit,
    kit 4, replaces a factory kit. name glass garden"). SONG: the song and the entry ("entry 3, pattern 3, african
    bell, 2 times"), each edit. FACTORY RESTORE: the question.
  - every message ("sticks muted", "locks cleared, step 5"); a failure (SAVE FAILED, SETTINGS NOT SAVED) as a warning.
  Wording per fm1-reader's RULES.md: full words (the tracks' full names, "pattern 7" for P07), no symbols. Never
  blocks: a message the USB queue has no room for is dropped. The platform's main loop calls the app's `app_sysex()`
  hook (ported from Solinaesque) before the update entry; it takes only frames starting 7D 53 52.
- **MIDItoSpeech sidecar** (`docs/synthaccess/Percolator.json`, for https://github.com/IDMNYU/synthaccess
  MIDItoSpeech, built 2026-11-27): what MIDI OUT sends that MIDItoSpeech reads: CC 1 / 2 / 4 / 11 as frequency,
  energy, objects, decay (the value, 0..127, as the screen shows it), Program Change as "pattern" with the 32 slots
  (the factory ones by name: "7, rain"). Notes and clock are left out (MIDItoSpeech reads controls). Generated from
  the firmware's tables and the reader's own wording (`tools/gen_synthaccess.c`); the suite checks it is current.
- **USB name:** "Percolator FM-1" (the USB product string, firmware/src/usb.c, changed on request 2026-11-26 as in
  Solinaesque and Looching 2026); it keeps "FM-1", by which fm1_install.py and the web installer find the unit. The
  update loader stays "Felucca Update"; the package identity stays FM-1_900. Release builds are named
  `percolator-X.Y.fwsc`. A host that knew the unit as "Felucca" (or an earlier firmware's name) may show the new
  name only after the cable is plugged in again; a DAW must select the new port (and enable sync on it for the
  clock: many hide clock by default).

## USB audio

The FM-1 is also a class-compliant USB audio input (Felucca's, `firmware/src/usb.c`): 4 channels, 16-bit, 44.1 kHz.

- **Channels 1–2:** the mix at the kit's MASTER (FX 4), through the same soft limit, but before the MASTER pot (the
  pot sets the speaker only). GLOBAL 3's OUTPUT: INTERNAL (the speaker only; the stream sends silence), USB (the
  stream only; the speaker silent), BOTH (the default).
- **Channels 3–4:** with GLOBAL 3's SCREEN OUT on, a copy of the screen at 6 frames a second
  (`firmware/src/scrout.c`, [docs/SCREEN_STREAM.md](SCREEN_STREAM.md)); its palette is the theme's 16 colours. Off
  (the default): zeros. Never to a speaker: it is full-scale data. In Max,
  [fm1screen](https://github.com/rev3rend/fm1screen)'s `fm1.screen~` shows it. The screen's 28 800-byte copy is in
  RAM (`FELUCCA_SCROUT_RAM`: the pool is full), the USB block in the pool.
- HOME's top line shows `USB` while a computer records, `USB !n` after n glitches, `MIDI ONLY` in the safe mode.
- **MIDI ONLY:** HOME held 0.5 s within 3 s of power-on: the plain MIDI device (Felucca 1.0's descriptors) until
  power-off, for a computer that does not get on with the audio function.
- A flash write (a SAVE, settings kept on leaving a page) stalls the chip and the stream for a moment.

## The repository and the web

- GitHub Actions CI (build and host tests), the code graph (graphify).
- A GitHub Pages site (`web/make_site.py`, a `pages.yml` workflow, as in Solinaesque and Looching 2026): the browser
  emulator, the web installer (`web/installer.html`) with the released `.fwsc`, and the docs.
- Licensing: the new code GPL-3.0-only, Copyright (C) 2026 R. Luke DuBois. The ported Shakers code and tables keep
  STK's copyright and MIT-style license notice (Perry R. Cook and Gary P. Scavone), recorded in `LICENSING.md` and
  `LICENSES/`.

## Open questions

- The CPU cost of the effects on top of the full model (41 % peak measured in milestone 2): a cap on sounding tracks
  only if the effects push the peak towards 80 %.
- (Settled 2026-11-26: MUTE / SOLO in STEP mode are C#5 / D#5; the white keys are only steps.)
- The encoders have no push switches (settled in the build): mute is on MUTE + pad and the TRACK page; tempo moves
  in whole BPM.
- (Settled in milestone 8: EDIT held + PRESETS chooses the kit.)
- The GRID's paired names (left / right on two rows) read well in the screenshots; confirm on the unit.
- Whether tracks should be re-assignable to another STK instrument (two maracas). Not in v1: track n is type n − 1.
- The exact accent law (energy add vs scale) and the ratchet ramp, by ear.
- Patterns longer than 16 steps (pages of 16): out of v1, the record has room for a second page later.

## Out of scope for v1

Audio input (none on the FM-1), samples, other STK instruments, per-track effects beyond the sends, MIDI out over
TRS (the FM-1 has TRS in only), patterns longer than 16 steps, re-assignable tracks, wireless.

## Milestones

Each can be tested on the host and heard in the emulator.

1. **Skeleton (done, 2026-11-26):** every control from the tables wired to a visible effect ("SOON" where not
   built); HOME GRID / TRACK, all nine pages, SAVE, SONG; all 23 tracks sound through a skeleton PhISEM voice (STK's
   collision process and energy decays, the first resonance and the equalizer, levels balanced by simulation in
   `tools/gen_shakers.py`) from the pads and MIDI; a basic step clock already plays trigs, accents, mute, solo and
   per-track length, records live, changes patterns at the bar line and sends notes out; every per-step setting is
   edited, shown and stored (played from milestone 5); patterns, kits, songs and settings saved and loaded.
   Measured: image 129 KB of 582 KB, RAM 7.5 KB of 50 KB, pool 111 KB of 391 KB; the audio ISR's static cost 2211
   (the start app's 867); the emulator renders the worst case (all 23 pads re-hit every ~23 ms) at ~300× real time.
   On the unit (2026-11-26): the sequence plays, levels even, tempo steady, no crackles; the CPU meter (added after
   the first install) reads ~10..15 % both with a sequence running and with a forearm across all the pads while it
   runs. That is the baseline for milestone 2's full model.
2. **The Shakers port (built 2026-11-26):** all 23 instruments, every resonance, the variation, the tubes, the ratchet
   and the drops (Sound, "The full model"); the four parameters on the knobs; checked against STK built on the host
   (`tests/shakers_test.c`: every instrument and case passes; the comparison found STK's swapped CC 4 / 11 and an
   overflow in the ratchet). Cost: the audio ISR's static cost 19302 (the skeleton's 2211: a loop over up to seven
   resonances inside the sample loop); the emulator renders the worst case at 92× real time (the skeleton 319×).
   On the unit (2026-11-26): CPU PEAK 41 % at most (a busy sequence with the coins and the chimes, and a forearm
   across all the pads while it runs), no late half, everything sounds right. No voice cap needed; ~40 % of the
   audio ISR is left for the effects (milestone 9).
3. **Sound tuning (done 2026-11-26):** levels balanced across the 23 (by simulation in gen_shakers.py; "levels feel
   good" on the unit), per-track level and pan, energy from MIDI velocity, the accent law (ACCENT adds up to a full
   hit's energy); added the master's soft limit (dense patterns at full volume clipped). By ear
   in the emulator and on the unit.
4. **The step sequencer (done 2026-11-26):** 16 steps × 23 tracks, trigs, accent, the clock, PLAY / STOP (a double
   tap restarts), track selection, the grid's playhead, mute / solo, per-track length, patterns saved and loaded (16
   slots, all kept in RAM), queued pattern change at the bar line, live record (no double hit when recorded ahead of
   the playhead). Built mostly in the skeleton; checked on the unit (steady tempo).
5. **Per-step features (done 2026-11-26):** parameter locks (all four, held while the sound rings, moved by the
   accent), probability (one roll per step, so a ratcheted step plays all its repeats or none; CHANCE BIAS on the
   RANDOM page), ratchets x2..x4 spread evenly over the step (FLAT, UP from 40 % to 100 % of the step's amplitude,
   DOWN the other way; stopping drops the repeats left). Tests prove each against a broken version.
6. **Conditions and time (done 2026-11-26):** conditional trigs (A:B, FIRST, NOT FIRST, FILL, NOT FILL), FILL on
   ARP held, nudge early and late (a lookahead for the early ones), per-track clock divide, swing, note repeat. The
   clock now runs at 4 ticks per 16th; each piece tested to the sample block and proved against a broken version.
   (The first install of it was a stale image: the link failed on a 64-bit divide the pi32v2 toolchain lacks, and
   the old firmware was installed. tests/run_tests.sh now refuses a firmware older than its sources. The STK
   comparison was also made to hold on Linux: STK's dice are the C library's rand(), different per platform.)
   Confirmed on the unit (2026-11-26): conditions, divide, nudge, swing and note repeat all work.
7. **MIDI sync (done 2026-11-26):** clock in (EXT / AUTO) with a locked smooth follower, clock out, start / stop /
   continue / song position, PLAY deferring to the master. Tests drive a clock at 120 and 150 BPM, pause it, stop,
   continue, set a song position, and check AUTO's fall-back and that nothing is sent while following; each proved
   against a broken version. (Found by them: a first clock's interval, measured from boot, overflowed; and continue
   mid-step played nothing until the next step: now it resumes on the next 16th, as MIDI counts.) Confirmed on the
   unit with a DAW (2026-11-26): clock out and in work, once the DAW selected the renamed port with sync enabled.
8. **Songs and kits (done 2026-11-26):** song playback from the SONG screen (from an entry, ONCE / LOOP, on with the
   screen closed, the header's position, giving way to a pattern chosen by hand, armed for an external clock's
   start); kits chosen with EDIT + PRESETS (all four in RAM) and shown in the header; SAVE for all three. Tests play
   a two-entry song through the UI end to end, loop it, start it from an entry, arm it for FA, and check that the
   sound follows the kit chosen.
9. **Effects (built 2026-11-26):** the chain filter / drive (PRE or POST) → chorus → ping-pong delay → short room →
   limiter, on the FPU, from the kit's settings; FX pages in the chain's order. Tests: the delay's first echo on the
   left at the set time and the second on the right, the room's tail and its exact silence, the chorus's stereo, the
   filter darker / brighter, drive, PRE against POST, app_audio_stop; each proved against a broken version. Pool 324
   KB of 391 KB; no soft float in the chain. CPU with every effect on: to measure on the unit.
9b. **Factory content (built 2026-11-27):** 32 patterns (P01..P24 factory, named, the rest blank; the names and
   the 24 patterns on request the same day), 12 kits (K1..K8
   factory), 8 songs (S1..S4 factory tours), the kit link, KIT FOLLOWS PATTERN and FACTORY RESTORE on GLOBAL 3, the
   old layout migrated. Tests: the fresh unit's content, every factory pattern sounding, the kit link on and off and
   saved, the migration written once, the restore through the UI; each proved against a broken version.
10. **Accessibility (built 2026-11-27):** the fm1-reader screen reader (MIDI, "Screen reader": `sr.c`, `speak.c`,
    the `app_sysex` hook from Solinaesque) and the MIDItoSpeech sidecar, with MIDI OUT's CCs and Program Change for
    it. Tests: the HELLO answer byte for byte, silence before HELLO and after BYE / 5 s, the update frames left alone,
    what every screen says and each edit, every page's readout and every track's name within the rules, a full
    queue; the CCs, Program Change, no burst and no echo; each proved against a broken version.
11. **The web (done 2026-11-27):** release v1.0 (https://github.com/rev3rend/percolator/releases/tag/v1.0: the
    package, the app, SHA256SUMS; `./build.sh --release 1.0`), installed on the unit and checked there as a screen
    reader would (the HELLO answer "PERCOLATOR v1.0" and the grid's readout over USB); the web installer on GitHub
    Pages (https://rev3rend.github.io/percolator/webapp/installer/) serving exactly the released package; the
    emulator stamped v1.0 (`EMU_VERSION=v1.0 sh web/emu/build.sh`) and published, linked from the README.
