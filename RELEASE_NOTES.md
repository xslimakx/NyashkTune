## NyashkTune 3.0.3

Tested on real voices: VocalSet, 20 professional singers (9 female, 11 male), 119 song excerpts (about 25 min), sung straight and with vibrato. Every take was run through the tuner in two modes (defaults, and hard: Speed 0 / Vibrato Off), and the output was checked with an independent pitch tracker.

- **A wide vibrato no longer flips the note.** A vibrato of ±0.7–1.5 semitones (classical singing, pop ballads) was not recognised as vibrato: the tuner took every swing for a move to another note, and the target jumped to the neighbouring note twice per cycle. It sounded like a warble in both modes, and Vibrato On flattened the vibrato instead of keeping it. Now the note holds: Vibrato On keeps the singer's vibrato, Vibrato Off flattens it cleanly onto the note. Quick back-and-forth note flips (under 150 ms) went from 110 to 47 per minute.
- **A male voice is no longer read an octave and a fifth high.** When the first formant of a vowel ("ah", "oh") sits on the 3rd harmonic, the detector took a third of the period: the note was read 19 semitones high, a different note entirely, sometimes for a whole second. The tuner pulled the voice towards the wrong note and spliced at a third of a period. Octave-high readings are rarer too. Detector errors confirmed by the independent check: an octave high, 5710 → 715 frames (male) and 661 → 223 (female); an octave and a fifth high, 5336 → 1011 and 330 → 191.
- **Fast slides at the end of a note.** When a slide stopped right between two notes, the note choice restarted every few ms and the correction kept pulling towards the old note for up to 100 ms. During a fast slide the held correction is now let go smoothly, so the slide comes through as sung.
- With the default settings the voice is corrected by more than 0.75 semitones 2.3 % of the time (was 6.4 %). Pulls of more than a semitone lasting over 15 ms: 23 (was 98).
- New tests: a ±1 semitone vibrato in both modes (the old version flipped the note 28 times), and a male vowel with a strong 3rd harmonic (the old version read every frame 19 semitones high). CPU use is unchanged (~2.4 % at block size 64), still no allocations on the audio thread.

## NyashkTune 3.0.2

Точність тюну в тональності. Перевірено на всіх 16 гамах у всіх 12 тональностях: 2064 прогони, частоти дискретизації 44,1 / 48 / 96 kHz, A = 432 / 440 / 446 Гц, низькі (C2–C3), середні й високі (до G5) голоси, ноти в гамі й поза нею, заспівані до 45 центів мимо. Скрізь ціль — нота гами, найближча до заспіваної, а при Speed 0 вихід точно на ній.

- **Початок ноти більше не «стрибає» на сусідню ноту.** Перші 10–20 мс ноти після вдиху детектор читав на 1–2,6 півтона вище, а шумний початок (приголосна, вдих) іноді на квінту вище. Тому в E major нота B часто починалась на C# (або F#) і за 30–80 мс поверталась назад. Тепер такі кадри не враховуються. На реальному записі в E major з налаштуваннями за замовчуванням таких перескоків «туди-назад» стало 7 замість 26, частка часу поза тональністю — 7,1 % замість 10,8 % (решта — плавні переходи між нотами, Note Transition 40 мс).
- **Tolerance тепер працює і в гамі, а не лише в Chromatic.** Межа між двома нотами гами, що стоять через тон (B і C# в E major), рахувалась як між сусідніми півтонами. Тому Tolerance Cents / Time там нічого не робили, і голос на C перемикався B ↔ C# (стрибок на цілий тон) кілька разів на секунду. Тепер межа рахується справжня, а захист від мерехтіння більший для більших стрибків.
- **Vibrato On: правильна нота після кроку.** Після переходу на сусідню ноту «центр» вібрато міг скластися зі старої і нової ноти, і на 0,1–0,25 с вибиралась нота гами з іншого боку (наприклад, G замість Bb або E замість D#). Тепер вібрато визнається, тільки якщо його коливання повторюються з тією самою шириною.
- **Pitch Up / Pitch Down на ноту Bypass.** Якщо нота з Pitch Up / Down вела на ноту в стані Bypass, голос лишався як заспіваний, тобто поза тональністю. Тепер його ставить на ту ноту, а Bypass діє лише тоді, коли голос справді на ній.

## NyashkTune 3.0.1

Перевірка на стабільність і доведення ядра 3.0.

- Менша затримка: ступінь формант тепер 11 мс замість 21 мс, корекція формант така сама (виміряно на голосній при зсуві ±4 півтони). Загальна затримка: ≈ 38 мс для Generic (було ≈ 48 мс у 3.0.0 і ≈ 40 мс у 2.x), ≈ 19 мс для Soprano, ≈ 48 мс для Bass.
- Короткі провали детектора посеред ноти (кілька мс придиху, пропущений кадр) більше не відпускають корекцію: раніше на 10–20 мс могла проскочити неприкладена висота.
- Стерео-вокал у протифазі (сума каналів гасить голос) тепер відстежується: аналіз автоматично бере різницю каналів.
- Новий тест стабільності: 44.1 / 48 / 88.2 / 96 / 192 кГц, моно і стерео, тиша, DC, шум, свіп 40 Гц–2 кГц, квадрат на 0 дБ, денормали, NaN / Inf у вході, вокал — вихід завжди скінченний і без перевантаження, тиша лишається тишею, голова читання не виходить за своє вікно. Нуль алокацій в аудіопотоці; блок 64 при 48 кГц — у середньому 2.2 % бюджету, найважчий 6 %.
- Підготовка до нових версій Rust (жодних змін у роботі).

## NyashkTune 3.0.0

Нове ядро тюну — метод класичного real-time тюнера (як в Auto-Tune: ресемплінг із повтором / пропуском цілих періодів голосу).

- Прибрано «стук» і випадкову басову ноту. На вокалі з придихом і ревером детектор висоти інколи читав ноту в кілька разів нижче (жіночий голос 420 Гц як 84 Гц на кількасот мс), і синтез гранами збирав голос із цим хибним кроком — низький гул до +51 дБ на 40–110 Гц. Тепер зсув висоти робиться ресемплінгом, а перескоки — тільки на цілу кількість періодів у точці, де форма хвилі збігається найкраще, з кросфейдом. Навіть помилка детектора на октаву не ламає звук. На тестовому вокалі з придихом і ревером зайвого басу більше немає.
- Новий детектор висоти (McLeod, NSDF): бере найкоротший період, що чисто повторюється, плюс захист від помилок на октаву на стику двох нот. Помилки «на октаву нижче» на вокалі з придихом і ревером: жіночий 487 → 3, чоловічий 99 → 37 блоків з ~22 000. Чистий голос і бас — 0, як і раніше.
- Корекція формант (Formant Corrected) — окремою спектральною ступенню після зсуву.
- Затримка трохи більша: ≈ 40–50 мс замість ≈ 30–40 мс (DAW компенсує автоматично).
- Процесор той самий (~2.6 % на блоці 64), алокацій в аудіопотоці нуль.

## NyashkTune 2.0.9

- Прибрано писк/клацання, яке з'являлося «через раз», і в рендері теж. Коли низька нота починалася одразу після вдиху чи приголосної, перший гран голосу виходив набагато довшим за попередні й обрізався посеред вікна — різкий клац. Чи влучало це, залежало від того, з якого семпла почалося відтворення, тому один рендер був чистий, а наступний ні. Тепер такий гран просто стартує на кілька мс пізніше й плавно наздоганяє. На 16 рендерах з різних точок старту: вокал, опущений на октаву, 187 → 0 клацань, на квінту 85 → 0, звичайний вокал і так 0. Додано тест на це.

## NyashkTune 2.0.8

- Тюн більше не тріщить і не «лагає» час від часу. Головна причина: у кожному аудіоблоці бралося глобальне блокування (лишилося від демо-режиму для скріншотів), спільне для всіх копій плагіна. Коли Bitwig обробляв дві доріжки з Тюном паралельно, один аудіопотік чекав на інший, і блок не встигав — звідси випадкові писки «через раз», яких немає в рендері. Тепер перевірка без блокувань.
- Удвічі менше навантаження на процесор і рівніше: пошук висоти оновлюється по семплу замість великого розрахунку раз на 4 мс, FFT корекції формант — на SIMD (rustfft), вікно грана без косинуса на кожен семпл. На вокалі з блоком 64: середнє 40 → 20 мкс, найважчий блок 183 → 81 мкс. Звук той самий (різниця нижче −78 дБ, ноти збігаються 1:1), алокацій в аудіопотоці нуль.

## NyashkTune 2.0.7

- Кілька вікон наших плагінів тепер відкриваються одразу: друге вікно більше не чекає ~1.5 с, а перше не закривається й не відкривається заново. Раніше кожне вікно чекало, поки закриються всі інші вікна в процесі, тепер — лише своє попереднє (відкриття 1511 → 3 мс, закриття 1005 → 21 мс).

## NyashkTune 2.0.6

- Formant Correction більше не приглушує верх: коли тюн зсуває ноту, вокал губив 1.5–2.3 дБ вище 3 кГц («повітря», дихання, шум голосу гасили одне одного між сусідніми гранами PSOLA). Тепер гран ресемплиться на коефіцієнт зсуву (сусідні грани складаються в фазі, як без зсуву), а форманти повертаються на місце через спектральну обвідну. На реальному вокалі: 3–6 кГц −1.5 → −0.3 дБ, 6–12 кГц −1.6 → −0.4 дБ, точність нот та сама. CPU ≈ +1 % реального часу.

## NyashkTune 2.0.5

- Голос, опущений на октаву (−12), тепер коригується: детектор шукає висоту від 40 Гц (було від 50 Гц), а пресет Voice Range «Bass» починається з G1 (було C2). Раніше такий голос на найнижчих нотах приблизно чверть часу не розпізнавався і проходив без корекції.

## NyashkTune 2.0.4

- Виправлено стрибки на октаву:
  - ноти вище 1000 Гц (високий жіночий вокал, фальцет, неправильно виставлений діапазон) детектор читав на октаву нижче, і звук на них міг падати на октаву. Тепер він завжди шукає висоту до 1600 Гц;
  - на початку ноти, коли друга гармоніка сильніша за основну (голосні «і», «у», слабка основна частота), детектор іноді на 10–30 мс брав октаву вище. Тепер вибирається найчистіший збіг, а не перший, а кадри на стику двох нот із сумнівним октавним стрибком пропускаються.
- Новий тест: високі ноти над діапазоном і слабка основна частота — 0 октавних помилок (стара версія — 338 блоків).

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
