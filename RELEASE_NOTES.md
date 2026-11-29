## NyashkTune 3.0.4

Checked on a real male vocal in E major (sung partly off the key):

- The tuner itself held up: at Speed 0 the output is on an E major note all the time (no off-key stretch of 50 ms or more), with the default settings only four 60 ms glides into a note.
- **No more C#6 after the end of a note.** A breath / "s" / "sh" with a resonance around 1.1 kHz at the end of notes was read as a voiced C#6 for up to 120 ms: the display jumped two octaves up and the target followed. A voice repeats almost as clearly eight periods on; a resonance of noise fades with every period - such readings are now unvoiced. A jump of more than an octave up from the note being followed must also be as clear as the first reading of a note. False high readings on that vocal: 343 → 61 blocks; no effect on real singing (VocalSet, 20 singers: the same voiced time and note accuracy).
- New test: a noise resonance after a sung note is not read as a voice.

## NyashkTune 3.0.3

Tested on real voices: VocalSet, 20 professional singers (9 female, 11 male), 119 song excerpts (about 25 min), sung straight and with vibrato. Every take was run through the tuner in two modes (defaults, and hard: Speed 0 / Vibrato Off), and the output was checked with an independent pitch tracker.

- **A wide vibrato no longer flips the note.** A vibrato of ±0.7–1.5 semitones (classical singing, pop ballads) was not recognised as vibrato: the tuner took every swing for a move to another note, and the target jumped to the neighbouring note twice per cycle. It sounded like a warble in both modes, and Vibrato On flattened the vibrato instead of keeping it. Now the note holds: Vibrato On keeps the singer's vibrato, Vibrato Off flattens it cleanly onto the note. Quick back-and-forth note flips (under 150 ms) went from 110 to 47 per minute.
- **A male voice is no longer read an octave and a fifth high.** When the first formant of a vowel ("ah", "oh") sits on the 3rd harmonic, the detector took a third of the period: the note was read 19 semitones high, a different note entirely, sometimes for a whole second. The tuner pulled the voice towards the wrong note and spliced at a third of a period. Octave-high readings are rarer too. Detector errors confirmed by the independent check: an octave high, 5710 → 715 frames (male) and 661 → 223 (female); an octave and a fifth high, 5336 → 1011 and 330 → 191.
- **Fast slides at the end of a note.** When a slide stopped right between two notes, the note choice restarted every few ms and the correction kept pulling towards the old note for up to 100 ms. During a fast slide the held correction is now let go smoothly, so the slide comes through as sung.
- With the default settings the voice is corrected by more than 0.75 semitones 2.3 % of the time (was 6.4 %). Pulls of more than a semitone lasting over 15 ms: 23 (was 98).
- New tests: a ±1 semitone vibrato in both modes (the old version flipped the note 28 times), and a male vowel with a strong 3rd harmonic (the old version read every frame 19 semitones high). CPU use is unchanged (~2.4 % at block size 64), still no allocations on the audio thread.

## NyashkTune 3.0.2

Tuning accuracy in a key. Checked on all 16 scales in all 12 keys: 2064 runs, sample rates 44.1 / 48 / 96 kHz, A = 432 / 440 / 446 Hz, low (C2–C3), middle and high (up to G5) voices, notes in and out of the scale, sung up to 45 cents off. Everywhere the target is the scale note nearest to what was sung, and at Speed 0 the output lands exactly on it.

- **A note start no longer "jumps" to the neighbouring note.** The detector read the first 10–20 ms of a note after a breath 1–2.6 semitones high, and a noisy start (a consonant, a breath) sometimes a fifth high. So in E major a B often started on C# (or F#) and came back after 30–80 ms. Such frames are now ignored. On a real E major recording with the default settings these back-and-forth jumps went from 26 to 7, and the share of time out of key from 10.8 % to 7.1 % (the rest are smooth transitions between notes, Note Transition 40 ms).
- **Tolerance now works in a scale too, not only in Chromatic.** The border between two scale notes a whole tone apart (B and C# in E major) was computed as if they were neighbouring semitones. So Tolerance Cents / Time did nothing there, and a voice on C switched B ↔ C# (a whole-tone jump) several times a second. The border is now the real one, and the anti-flicker guard is larger for larger jumps.
- **Vibrato On: the right note after a step.** After a move to the neighbouring note the vibrato "centre" could be made of the old and the new note, and for 0.1–0.25 s the scale note on the other side was chosen (for example, G instead of Bb or E instead of D#). A vibrato is now accepted only if its swings repeat with the same width.
- **Pitch Up / Pitch Down onto a Bypass note.** If a Pitch Up / Down note led to a note set to Bypass, the voice stayed as sung, i.e. out of key. Now it is put on that note, and Bypass applies only when the voice really is on it.

## NyashkTune 3.0.1

Stability check and finishing touches to the 3.0 core.

- Lower latency: the formant stage is now 11 ms instead of 21 ms, with the same formant correction (measured on a vowel shifted by ±4 semitones). Total latency: ≈ 38 ms for Generic (was ≈ 48 ms in 3.0.0 and ≈ 40 ms in 2.x), ≈ 19 ms for Soprano, ≈ 48 ms for Bass.
- Short detector dropouts in the middle of a note (a few ms of breath, a missed frame) no longer let go of the correction: before, the uncorrected pitch could slip through for 10–20 ms.
- A stereo vocal in opposite phase (the sum of the channels cancels the voice) is now tracked: the analysis automatically takes the difference of the channels.
- A new stability test: 44.1 / 48 / 88.2 / 96 / 192 kHz, mono and stereo, silence, DC, noise, a 40 Hz–2 kHz sweep, a 0 dB square wave, denormals, NaN / Inf in the input, vocals — the output is always finite and never overloads, silence stays silent, the read head never leaves its window. Zero allocations on the audio thread; block 64 at 48 kHz — 2.2 % of the budget on average, 6 % for the heaviest block.
- Preparation for newer Rust versions (no change in behaviour).

## NyashkTune 3.0.0

A new tuning core — the method of the classic real-time tuner (as in Auto-Tune: resampling with whole periods of the voice repeated / skipped).

- Removed the "knock" and the random bass note. On a breathy vocal with reverb the pitch detector sometimes read the note several times too low (a 420 Hz female voice as 84 Hz for a few hundred ms), and the grain synthesis built the voice with that wrong period — a low rumble of up to +51 dB at 40–110 Hz. Now the pitch is shifted by resampling, and jumps are made only by a whole number of periods, at the point where the waveform matches best, with a crossfade. Even an octave error of the detector does not break the sound. The test breathy vocal with reverb has no extra bass any more.
- A new pitch detector (McLeod, NSDF): takes the shortest period that repeats cleanly, plus protection against octave errors where two notes meet. "Octave low" errors on a breathy vocal with reverb: female 487 → 3, male 99 → 37 blocks out of ~22,000. Clean voice and bass — 0, as before.
- Formant correction (Formant Corrected) — as a separate spectral stage after the shift.
- Slightly higher latency: ≈ 40–50 ms instead of ≈ 30–40 ms (the DAW compensates automatically).
- Same CPU use (~2.6 % at block size 64), zero allocations on the audio thread.

## NyashkTune 2.0.9

- Removed the squeak/click that came "every other time", in renders too. When a low note started right after a breath or a consonant, the first grain of the voice came out much longer than the ones before and was cut off in the middle of its window — a sharp click. Whether it hit depended on the sample playback started from, so one render was clean and the next was not. Now such a grain just starts a few ms later and smoothly catches up. Over 16 renders from different start points: a vocal pitched down an octave, 187 → 0 clicks; a fifth down, 85 → 0; a normal vocal was 0 already. Added a test for it.

## NyashkTune 2.0.8

- The tuner no longer crackles or "lags" from time to time. The main cause: every audio block took a global lock (left over from the screenshot demo mode) shared by all copies of the plugin. When Bitwig processed two tracks with Tune in parallel, one audio thread waited for the other and the block missed its deadline — hence the random squeaks "every other time" that are not in the render. The check is now lock-free.
- Half the CPU load, and more even: the pitch search is updated per sample instead of one big computation every 4 ms, the formant correction FFT uses SIMD (rustfft), the grain window has no cosine per sample. On a vocal at block size 64: average 40 → 20 µs, the heaviest block 183 → 81 µs. The sound is the same (difference below −78 dB, the notes match 1:1), zero allocations on the audio thread.

## NyashkTune 2.0.7

- Several windows of our plugins now open at once: the second window no longer waits ~1.5 s, and the first one no longer closes and reopens. Before, each window waited for all other windows in the process to close, now only for its own previous one (opening 1511 → 3 ms, closing 1005 → 21 ms).

## NyashkTune 2.0.6

- Formant Correction no longer dulls the top end: when the tuner shifted a note, the vocal lost 1.5–2.3 dB above 3 kHz ("air", breath and voice noise cancelled out between neighbouring PSOLA grains). Now the grain is resampled by the shift ratio (neighbouring grains add up in phase, as with no shift), and the formants are put back in place through the spectral envelope. On a real vocal: 3–6 kHz −1.5 → −0.3 dB, 6–12 kHz −1.6 → −0.4 dB, the same note accuracy. CPU ≈ +1 % of real time.

## NyashkTune 2.0.5

- A voice pitched down an octave (−12) is now corrected: the detector searches for the pitch from 40 Hz (was 50 Hz), and the "Bass" Voice Range preset starts at G1 (was C2). Before, such a voice on the lowest notes was not recognised about a quarter of the time and passed through uncorrected.

## NyashkTune 2.0.4

- Fixed octave jumps:
  - the detector read notes above 1000 Hz (high female vocals, falsetto, a wrongly set range) an octave low, and the sound on them could drop an octave. It now always searches for the pitch up to 1600 Hz;
  - at the start of a note, when the second harmonic is stronger than the fundamental (the vowels "ee", "oo", a weak fundamental), the detector sometimes took the octave above for 10–30 ms. Now the cleanest match is chosen rather than the first one, and frames with a doubtful octave jump where two notes meet are skipped.
- New test: high notes above the range and a weak fundamental — 0 octave errors (the old version — 338 blocks).

## NyashkTune 2.0.3

- Transpose far down (around -9 to -12 st) works: the same grain fix as NyashkFormant 1.0.3 (it came out near the original pitch before).

## NyashkTune 2.0.2

Correction with a key set fixed: on real singing it used to land on the scale notes barely more often than the raw voice (about 35 % of the time); now 60-65 % with the default settings and about 80 % with Speed and Note Transition at 0.

- **Vibrato On keeps only a real vibrato:** before it let through any movement that was not the slow note centre, so a wavering voice was hardly corrected. Now an unsteady voice is corrected and only a regular vibrato rides on top.
- **No wrong note after a step:** the end of one note and the start of the next were taken for a vibrato, and the midpoint between the two notes picked the wrong one. The turning points are forgotten on a step, and a vibrato ends when its next turn does not come.
- **Note Transition glides from where the voice is to the new note in exactly the set time;** inside a note the voice is held with Speed. A wobbly voice no longer spends the whole note in the slow transition.
- **New defaults:** Speed 5 ms (was 15), Note Transition 40 ms (was 120). Saved projects keep their own settings.

## NyashkTune 2.0.1

- **No more "hanging" notes:** while the voice has already crossed into another note and the switch only waits out the guard / Tolerance time, the correction no longer keeps pulling it back to the note it is leaving (up to half a semitone for ~200 ms before). Measured over 72 runs with real and synthetic voices (clean, noise, reverb, breath): frames pulled more than a semitone away 1.7 % -> 0 %.
- **Slides no longer stop on the notes in between:** while the note centre glides faster than 8 st/s no note is chosen on the way, and the fast "far" switch waits until the slide has stopped (a 60 -> 58 slide used to settle on 59 first). Short wrong-note blips 2.5x fewer.
- A voice sitting just past the half-way point to the next note (42-58 c) now switches after ~50 ms instead of ~135 ms.
- Keyboard redrawn: a NOTES row with one button per note name (in key / skipped with a strike / pitch up / pitch down / bypass), the keys show the states (darker = skipped, arrows, a blue dot for bypass), the target lights up, click a key to change its note; drag tabs on the range edges.
- Reference / Depth / Amount knobs no longer sit under the panel titles.
- A window size saved by 1.x is opened with the new proportions (was cut off).

## NyashkTune 2.0.0

Rebuilt around the controls and the logic of a classic real-time tuner. Everything else is gone.

- **Controls:** Speed (default 15 ms) and Note Transition (120 ms) with Link; **Tolerance** in cents (Off–40) and time (Off–300 ms); **Vibrato** On / Off with **Depth** 0–200 %; **Correction** On / Off and amount; **Formant** Corrected / Non-corrected; Reference ±100 cents; Root, Scale, Reset Scale, Voice range, MIDI target.
- **Keyboard** with note states for every note: Legal, Illegal, Illegal – pitch up, Illegal – pitch down, Bypass; the correction **range** is dragged on the keyboard, notes outside it pass uncorrected.
- **Natural by default:** with Vibrato On only the note centre is corrected and the singer's own vibrato is kept (or flattened / widened with Depth). The note is always chosen on the vibrato-free centre, so a wide vibrato never flips it to a neighbour - in either mode.
- **Cleaner sound:** the resynthesis lays every grain at the real distance to the next pitch mark. Before, grains drifted against the original even with no correction (periods dropped / repeated, a rougher sound); with no correction the voice now comes out as it went in (~50 dB instead of ~28 dB match).
- **Removed:** ULTRA, harmony voices, Air / Drive, the synthetic vibrato, formant shift and its algorithms, Flex-Tune, Humanize, Transpose / Detune, Mix, Gate, input / output gain, the preset browser and the pitch graph. New correction meter (arc, cents) with the target note, IN / OUT meters.
- Old projects: Root, Scale, Speed, Note Transition, Link, Amount, Reference and MIDI target load; the rest starts from the new defaults.

## NyashkTune 1.1.4

- **No more horrible jumps and broken sound.** On a fast slide of the voice, after a leap, or when the pitch detector slipped an octave, the tuner kept the old note for tens of milliseconds and pulled the voice 2-5 semitones away, sometimes a whole octave (12 st). With Retune 0 this was heard as a gargled, broken sound and as the tall spikes on the display. Now the tuner never pulls the voice further than its nearest note for more than ~12 ms, and an octave slip costs nothing (the correction never moves the voice by a whole octave).
- Checked on real a cappella and speech recordings, not only on synthetic voices: before, the voice was pulled beyond its nearest note for up to 145 ms at a time (up to 12 st); now for at most 12 ms. Detection stays within ~5 cents of a reference pitch tracker (pYIN) on singing, with almost no octave errors.
- New regression tests for this (`never_pulls_far_from_the_nearest_note`, and `real_voice_never_pulls_far` on your own recordings via `NYASHK_VOICE_DIR`), plus an offline tool `examples/run_raw.rs` to run the engine over a recording and log what it does.

## NyashkTune 1.1.3

- **Notes no longer get missed at high Tracking.** A note sung a little off (25-40 cents) right after a step could stay on the previous note for the whole held note when Tracking was high. Tracking now only delays a switch for a moment; if your voice stays nearer to another note, the tuner always moves to it.
- **Cleaner transitions.** On a jump of about a semitone or more the tuner used to drag through the notes in between and could settle on one of them (61 -> 59 landing on 60). It now goes straight to the new note.
- **Faster landing on the new note:** about 45-55 ms at the default Tracking (it was up to 250 ms at Tracking 100 %, now about 100-150 ms there).
- **ULTRA steps on time.** ULTRA no longer slows down the note choice, and a wide vibrato no longer flips it to the neighbouring note (it stays within 2 cents of the note).
- **Octave leaps.** After a leap up of about an octave the pitch detector could stay an octave low for the whole note (wrong octave on screen, rougher shifting). It now follows the leap.
- New stress tests: hundreds of sung transitions (jumps, glides, scoops, off-pitch notes with vibrato; chromatic and minor/phrygian scales; every Tracking / ULTRA / Retune setting) must never pick a note outside the jump, never show steps on a clean jump, land quickly and sit on the note.

## NyashkTune v1.1.2

- **Alt-tab fix (Linux):** after alt-tab, minimising or covering the window, parts of the picture (backgrounds, knobs, images) could stay blank until something on them moved. The window is now drawn again in full whenever the system throws its contents away, and pictures are no longer lost while the window is hidden or a frame is skipped.
- Smoother images in the CPU renderer (used when Vulkan is not available): pictures drawn smaller than their real size, such as knobs and photos, are now scaled with mipmaps instead of picking single pixels, so they no longer look grainy or jagged.
- **Display fix:** the built-in CPU renderer (used when Vulkan is not available) drew pixels on the shared edges of triangles twice, which showed as brighter seams and specks in see-through fills (spectra, curves, bars). It now uses an exact fill rule like a GPU: every pixel is drawn once, without holes.
- Pitch display: note names at the very top and bottom edge are no longer cut in half.
- The second spelling under the black keys (D♭, E♭ ...) is easier to read.
- Transpose, voice intervals, Air and voice levels no longer show "-0".
- Value boxes have a small gap between them, and a value that would not fit its box is drawn smaller instead of running over the frame.
- Clicking a value box and pressing Enter no longer changes a value whose unit matters (for example "1.03 s" was read back as 1.03 ms).
- New automatic test: every parameter's text is typed back over its whole range and must give the same value.

## NyashkTune v1.1.1

- **Voice range no longer caps high notes.** The range now sets only the lowest note (and the latency); upwards the tuner always searches to at least about C6. Before, with *Bass* (top ~F4) a voice going above it was read an octave too low and the chosen note jumped while gliding through F4 (test: C4 -> C5 glide with Bass, 878 blocks on a wrong note before, 0 now). Low bass notes are still found without octave errors.
- **Switching ULTRA off brings back the normal sound at once** (tested: vibrato is back to the same amount as with ULTRA never used). The *ULTRA Hard Steps* preset no longer sets Retune and Transition to 0 ms, so after switching ULTRA off you are not left with a hard 0 ms tune.

## NyashkTune v1.1.0

### New in this build
- **ULTRA**: a switch and an amount knob (TRACKING panel). At 100 % the voice sits exactly on the note and steps to the next one instantly, like a MIDI note: no glide, no vibrato, no drift, even with slow Retune settings. Switch it off and everything is as before. New preset *ULTRA Hard Steps*.
- **Steadier tracking**: the note is chosen from a lightly smoothed pitch and has to hold for a moment before the tuner moves, so a voice sitting between two notes, a crack or a scoop no longer flickers between neighbours. Big jumps are still taken at once.
- **Flats**: every black key shows both spellings (C♯ / D♭); the ♯ / ♭ switch on the pitch display chooses which one is used everywhere (display, note names, key list). The host also shows "C# / Db".
- Steadier pitch display (the lines are median-filtered, single-frame spikes are gone).
- **Fixed:** *Voice 1 / 2 On* shared a parameter ID with *Custom Note C / C♯*, so the host and saved projects mixed the two up (found by the Steinberg VST3 validator). The voice switches have their own ID now; in projects saved with older versions the two voice switches start off.

## NyashkTune v1.0.1

NyashkTune is a realtime vocal pitch correction (autotune) VST3 plugin.

### New in this build
- **Selectable formant algorithm**: Classic, Smooth, Detailed, Vocal (LPC), Bend - plus Tilt and Follow, and a live formant map.
- **2 extra voices** (harmony / octave / doubler) with scale-aware intervals, level, pan, detune, formant and delay.
- **Antares-style extras**: Tracking, per-note BYPASS (right-click a note), Instrument range.
- **Colour**: Air and Drive; vibrato shapes (Sine / Triangle / Saw / Wander).
- **28 presets**, including *Anime Vocal* (+ Soft / Hyper / Idol), Chipmunk, Giant, Robot Choir, Gospel Choir and more.
- Preset browser (categories, search, favourites, stars) with your own saved presets (category folders; DELETE / OPEN FOLDER / RESCAN like in NyashkSynth); module switches (Formant / Voices / Colour / Vibrato) that skip what is off.
- Voices stay locked to real time at any interval (up to +/-24 st) and their sum is level-compensated with a soft safety, so loud harmony stacks no longer clip.
- New tabbed GUI (TUNE / FORMANT / VOICES).

Downloads: `NyashkTune-<OS>-VST3.zip`. Unzip and copy `NyashkTune.vst3` into your VST3 folder (Linux `~/.vst3/`, Windows `C:\\Program Files\\Common Files\\VST3\\`, macOS `~/Library/Audio/Plug-Ins/VST3/`; macOS builds are unsigned: `xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/NyashkTune.vst3`).
