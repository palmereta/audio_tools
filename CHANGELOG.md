# Changelog

What changed in each version of every Audio Tools plugin and of the launcher, newest version first.
Downloads are on the [releases](https://github.com/palmereta/audio_tools/releases) of this repository (one per version, tag
`<plugin>-v<version>`) and on https://audiotools.com.ar, where this changelog is also published in English and Spanish.

| Product | Current version |
|---|---|
| [AT20V](#at20v) | 1.0.7 |
| [AT101V](#at101v) | 1.0.7 |
| [AT42](#at42) | 1.0.8 |
| [AT700](#at700) | 1.0.5 |
| [ATFS1](#atfs1) | 1.0.6 |
| [ATMD](#atmd) | 1.0.3 |
| [AT303](#at303) | 1.0.3 |
| [Pallor](#pallor) | 1.0.2 |
| [Thrum](#thrum) | 1.0.3 |
| [AT330](#at330) | 1.0.0 |
| [DeviceNTI V](#devicenti-v) | 1.0.2 |
| [Orrery](#orrery) | 1.0.7 |
| [Valence](#valence) | 1.0.0 |
| [Murmur](#murmur) | 1.0.4 |
| [Halation](#halation) | 1.0.3 |
| [Tarnish](#tarnish) | 1.0.3 |
| [Plumb](#plumb) | 1.0.2 |
| [Lacquer](#lacquer) | 1.0.4 |
| [Audio Tools Launcher](#audio-tools-launcher) | 1.0.3 |

## AT20V

### 1.0.7

- Bypassing AT20V in REAPER while a note is held no longer leaves the note stuck when the bypass ends.
- MIDI out now leaves as late as AT20V's audio (its latency), so another instrument played through MIDI From is on time instead of 0.6 ms early.
- AT20V FX lists only the 21 presets that work on an audio track (effects, vocoder, guitar synth, self-playing), starting with Filter FX; presets that need audio in say "(Audio In)".
- Voice, Steam Locomotive and MS Hi-Hat are much louder, and 17 presets that touched 0 dBFS (Wind Chimes, Endless Drift, Bubbling Swamp, Aurora...) leave headroom.
- Five settings (Oversampling, MIDI Out, Bend Range, Vocoder Bands, Note Priority) are no longer automatable, so Ableton Live fills the device panel; the status bar shows the real version; a hidden editor no longer repaints. Manual: presets in Live's browser and the VST3 for MIDI out.

### 1.0.6

- The pitch wheel springs back to centre when you let go (hold Alt to leave it where it is) and turns the right way.
- Shift-drag from an output that already has a cable adds a second cable.
- The value bubble no longer freezes while you drag a knob; jacks light up as soon as a cable starts.
- The lower bar shows the real number of notes with unison; voices beyond the voice count finish their release instead of hanging.
- Sustain pedal and the momentary switch are separate; the wheel position is saved with the session.
- The latency of oversampling is reported to the host; AT20V FX bypasses with the dry sound in time.
- The preset name shows a * when you change something after loading it.

### 1.0.5

- The control wheel turns on its own axle on screen (it used to tip sideways) and springs back to centre when you let go; hold Alt to leave it where it is.

### 1.0.4

- The plugin now shows up in hosts as "Audio Tools AT20V", so it is easy to find in Ableton Live's browser; saved projects keep loading.
- AT20V FX works on an audio track with no MIDI: new Effect presets (Filter FX, Auto-Wah FX, Screaming Filter FX, Envelope Gate FX) run the input through the filters and let it open the amplifier, and AT20V FX opens with Filter FX.
- Knobs follow both vertical and horizontal drags.

### 1.0.3

- A complete user manual with screenshots, in English and Spanish, built into the plugin (Manual button) and on the website.

### 1.0.2

- Changing voices or unison while holding keys no longer leaves voices stuck or crashes; a quality change no longer strands notes.
- A feedback patch (SIGNAL OUT into EXT IN) saturates instead of going silent for good.
- EG2 hold follows the knob while it plays; the mod wheel and pitch bend add up instead of overwriting each other; the tail rings out up to 8 s.
- Notes released while the plugin is bypassed no longer stick; broken or incomplete saved settings load with defaults instead of failing.
- An occasional isolated click in the delay and reverb is gone.

### 1.0.1

- Much lower CPU use, especially on Windows, where it ran three to four times slower than on a Mac.
- The editor redraws only what changes and uses about a third less CPU.

### 1.0.0

- First release: a semi-modular synthesizer modeled on the 1978 Korg MS-20, with its full patch bay, plus AT20V FX to play audio through it.

## AT101V

### 1.0.7

- The mixer levels (Pulse, Saw, Sub Osc, Noise) and Volume follow automation sample by sample, not in steps of 32 samples.
- Manual: why REAPER lists every factory preset twice.

### 1.0.6

- Automating Mixer Saw, Mixer Pulse and the other knobs is smooth: no more zipper at the host's block rate.
- Renders are reproducible: an instance that played before, or an Audio Unit after a reset, sounds exactly like a fresh one; the host-clock sequencer and its MIDI out are identical at any buffer size.
- Bypassing in REAPER while a note is held no longer leaves it stuck; MIDI out now leaves as late as the audio (27 samples) instead of early.
- Oversampling and MIDI Out are no longer automatable, so Ableton Live fills the device panel; saved projects no longer change on every save; a hidden editor no longer repaints.
- Manual: presets in Live's browser, and the VST3 for MIDI out in Live and REAPER.

### 1.0.5

- Knob and slider moves are recorded as single gestures in host automation.
- MIDI Learn ignores channel-mode messages and the sustain pedal; the panic button goes first.
- The sequencer grid audition follows LOAD and KEY TRANSPOSE; Shift-drag no longer paints steps.
- The latency of oversampling is reported to the host; the preset name shows a * when edited.

### 1.0.4

- The plugin now shows up in hosts as "Audio Tools AT101V", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.3

- A complete user manual with screenshots, in English and Spanish, built into the plugin (Manual button) and on the website.

### 1.0.2

- MIDI out no longer leaves notes hanging when you transpose, switch modes or press panic; the arpeggiator never goes above note 127 and closes its notes when turned on over a held chord.
- Mono, poly, voices and unison can change with keys held; re-pressing the sustain pedal works; the host-synced arpeggiator waits for the grid.
- MIDI Learn no longer grabs the sustain pedal or channel-mode messages; pitch bend and modulation land on the exact event; drift no longer depends on the buffer size.
- Notes released while the plugin is bypassed no longer stick; broken or incomplete saved settings load with defaults instead of failing.
- An occasional isolated click in the effects is gone.

### 1.0.1

- Much lower CPU use, especially on Windows; the editor redraws only what changes.
- In poly with unison, the first chord on the upper voices no longer starts with a loud thump.

### 1.0.0

- First release: a monophonic synthesizer modeled on the 1982 Roland SH-101, with arpeggiator, a visual sequencer, polyphony, MIDI Learn and three panel colours.

## AT42

### 1.0.8

- The orbs respond to a click and a drag, not only to hovering: press on an orb (or touch it on a touch screen) to cover it with your hand, drag to move the hand away or onto another orb. The pointer gets a hand cursor over the orbs, and a bubble shows the hand and how many oscillators of that voice have MOD on, or tells you to turn MOD on when none has.
- The hand over each orb is a host parameter (Drone 1, 2, 4 and 5 Hand): your DAW records it in automation lanes, you can draw it or MIDI-learn it. Old projects open with no hand, exactly as they sounded.
- Reaching for the MOD buttons or the cv knob next to an orb no longer shades it and bends the drone.
- Cathedral of A, Low Choir, Shimmer Garden, Tape Memory and Reverse Hymn now have MOD on for one or two high oscillators, tuned so the chord is unchanged: the hand over the orb bends them down. Seven presets use the orbs now.
- Drone Tuning Chromatic is at concert pitch with VOLT at its default: the pitch that sounds, after VOLT, is what snaps to the semitone (it was 1.6 semitones flat). The knob bubble shows the note that sounds.
- Init: all six drone keys are audible (keys 3 to 6 had their mixer channels at zero).
- The sustain pedal (CC 64) holds keyboard notes and drone keys.
- Master and the mixer levels and pans follow automation sample by sample: no zipper on fast moves (sidebands 30 dB lower).
- Panel labels that the knobs, buttons and jacks covered can be read again (attack, release and cv of the drones, the bottom row's wave, rate, offsets, pulser and steps, the VCO jacks, x10/fm/am, the effector's cv x/y/z and more); the VOICE MIXER and ENVELOPE tabs no longer sit under knobs and jacks.
- Ten presets that had drifted quiet are re-leveled to about -17 dBFS like the rest, by 1 to 8.6 dB (Swarm and Microtonal Fog were the lowest); Init by 1.2 dB.
- Host parameter names: "Drone 3 Rate x10" instead of "Drone 3 x1 0". Changing Oversampling no longer allocates memory on the audio thread.
- Manual: the orbs (hover, press and drag, MOD, the Hand parameters, which presets use them), Chromatic, the sustain pedal and the mod wheel direction.

### 1.0.7

- A second offline render in a row with the Audio Unit (REAPER) sounds the same as the first: the host's reset now returns drones, oscillators and effects to a clean start, as preparing the plugin again already did.
- Manual: why REAPER lists every factory preset twice.

### 1.0.6

- Init plays from the keyboard: VCO A answers MIDI notes with no cables (the drones still wait for their keys).
- Bypassing in REAPER while a note is held no longer leaves it stuck.
- An envelope no longer stays open forever when LOOP is switched off with no key down.
- Saved projects no longer change on every save; a hidden editor no longer repaints.
- Manual: presets in Live's browser, Configure for the device panel in Live, and Piezo Percussion needs audio in.
- An instance that already played sounds exactly like a fresh one when the host prepares it again (before an offline render).

### 1.0.5

- Cables are saved safely while you patch; the MOD wheel (CC1) is centred.
- Buttons, switches and the joystick record clean automation gestures.
- The tune bubble shows the chromatic note; the orb's shadow no longer stays after closing.
- The latency of oversampling is reported to the host; the preset name shows a * when edited.

### 1.0.4

- The plugin now shows up in hosts as "Audio Tools AT42", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.3

- A complete user manual with screenshots, in English and Spanish, built into the plugin (Manual button) and on the website.

### 1.0.2

- Drone keys played from MIDI are released by panic and when the mode changes mid-note; turning the arpeggiator's HOLD off clears the latched notes.
- Long envelopes keep their timing at high sample rates; the host-synced gate follows the host tempo; stopping the transport no longer makes the LFOs jump.
- The Ochre reverse buffer is 4 s long; a broken audio input no longer stops the envelope follower; the key sequence is kept when a session loads.
- Notes released while the plugin is bypassed no longer stick; broken or incomplete saved settings load with defaults instead of failing.
- An occasional isolated click in the effects is gone.

### 1.0.1

- Much lower CPU use, especially on Windows; the editor redraws only what changes and uses almost half the CPU.
- The mixer inputs and the output are AC coupled like the hardware: presets such as Microtonal Fog no longer carry a DC offset.

### 1.0.0

- First release: an ambient drone machine modeled on the Elta Music SOLAR 42, with its light-controlled drones, oscillators, filters, effector, touch keyboard and 62-jack patch bay.

## AT700

### 1.0.5

- Bypassing in REAPER while a note is held (or sustained by the pedal) no longer leaves it stuck.
- Saved projects no longer change on every save; a hidden editor no longer repaints.
- Manual: presets in Live's browser, and Configure for the device panel in Live.
- An instance that already played sounds exactly like a fresh one when the host prepares it again (before an offline render).

### 1.0.4

- The sequencer no longer jumps back to step 1 with large host buffers, and CLOCK OUT no longer sticks high with an external clock.
- Multiple-to-multiple cables are no longer reversed; the BENDER lever moves on screen while you drag it.
- RANDOM no longer stops and restarts the sequencer; sustain pedal (CC64) works.
- The spring reverb sounds the same at every sample rate; the readouts of Clock Rate, ADSR and VCO LO show the right values.
- The latency of oversampling is reported to the host; the preset name shows a * when edited.

### 1.0.3

- The plugin now shows up in hosts as "Audio Tools AT700", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.2

- A complete user manual with screenshots, in English and Spanish, built into the plugin (Manual button) and on the website.

### 1.0.1

- Feedback patches (OUT into PAN IN, mult and phaser loops) stay bounded and recover instead of turning into a fixed DC level.
- The host-synced sequencer no longer drifts (about 100 ms every 10 minutes) and realigns on loops; Follow Transport works with the internal clock; sequence presets start as soon as they load.
- Pitch bend resets when it is disabled; the keyboard CV stops at 0 V.
- Notes released while the plugin is bypassed no longer stick; broken or incomplete saved settings load with defaults instead of failing.

### 1.0.0

- First release: a modular synthesizer modeled on the 1976 Roland System-700: the 17-module main console, the duophonic keyboard and the step sequencer, with 137 jacks and up to 8 voices.

## ATFS1

### 1.0.6

- A second offline render in a row with the Audio Unit (REAPER) sounds the same as the first: the host's reset now returns voices and effects to a clean start, as preparing the plugin again already did.
- Manual: why REAPER lists every factory preset twice.

### 1.0.5

- Renders are reproducible: an instance that played before sounds exactly like a fresh one.
- A value the host writes (Cutoff 0.6739) comes back exactly after reopening the project instead of rounded.
- Bypassing in REAPER while a note is held no longer leaves it stuck; a hidden editor no longer repaints.
- Manual: presets in Live's browser.
- The sound no longer depends on how the host splits its audio blocks (Audio Unit and VST3), and Release now acts when you let go of a key, so turning it down shortens notes already held.
- The 12 presets that reached 0 dBFS (Talking Formants, Shoo Bee Doo, Robot Voice, Space Talk...) leave about 1.5 dB of headroom.

### 1.0.4

- A reused voice always starts with its attack; All Notes Off releases the pedal and the held MIDI keys.
- Typing a value (Algorithm, Fine) sets the right number; Fine stops at 99.
- Clicking the formant sequence no longer forces Round; One-way and Round work with a single point.
- The LCD indicators and the effects diagram follow automation; the effects sound the same at every sample rate.
- The mouse wheel turns the knobs; the help line follows the control under the mouse.

### 1.0.3

- The plugin now shows up in hosts as "Audio Tools ATFS1", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.2

- A complete user manual with screenshots, in English and Spanish, built into the plugin (Manual button) and on the website.

### 1.0.1

- Fixed crashes when analysing very short WAV files at 96 or 192 kHz and with out-of-range operator levels, and glitches when voices and formant sequences change while playing.
- Switching mono and poly with keys held, events at the very end of a block and importing system exclusive from .mid files work; broken system exclusive is rejected.
- Formant sequences play up to 1000 % speed; the tail rings out up to 12 s.
- Notes released while the plugin is bypassed no longer stick; broken or incomplete saved settings load with defaults instead of failing.

### 1.0.0

- First release: a formant and FM synthesizer modeled on the 1998 Yamaha FS1R, with formant sequences that make it talk and sing.

## ATMD

### 1.0.3

- Automating Cutoff and Emphasis is smooth: no more zipper at the host's block rate.
- Bypassing in REAPER while a note is held no longer leaves it stuck; renders are reproducible after a re-prepare.
- Oversampling, A-440 and Phones Volume are no longer automatable, so Ableton Live fills the device panel; saved projects no longer change after the first reload; a hidden editor no longer repaints.
- Manual: presets in Live's browser.

### 1.0.2

- Changing voices or unison while holding keys no longer leaves notes hanging.
- The computer keyboard releases the right note in every octave; the MOD wheel is saved with the session and in user presets.
- Double-click resets a knob even after a tiny drag; OSC 3 FREQ reads right with CONTROL off; the OVERLOAD lamp catches every peak.
- Delay and reverb start clean; bypass keeps the on-screen keyboard.
- The latency of oversampling is reported to the host; the preset name shows a * when edited.

### 1.0.1

- The plugin now shows up in hosts as "Audio Tools ATMD", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.0

- First release: a monophonic synthesizer modeled on the Moog Minimoog Model D, with its transistor ladder filter, a 3D panel and a settings page.

## AT303

### 1.0.3

- A fresh AT303 is First Squelch, as the host's program list says, and choosing the first program works.
- Overdriven Ladder no longer has DC offset or slams 0 dBFS; the four Driven presets sit near the others.
- Bypassing in REAPER while a note is held no longer leaves it stuck; a hidden editor no longer repaints.
- Manual: presets in Live's browser.

### 1.0.2

- A slide into a closed gate no longer mutes the next note; changing the length or the pattern no longer skips steps.
- Triplets no longer leave a 5-step gap; host jumps and negative positions no longer drop a step or hang the gate.
- Mutate always changes something; Accent and Slide edit only in Pitch mode; Transpose and Accent velocity move in whole steps.
- Tempo works with the host stopped; Quality changes without cutting the note; the latency of oversampling is reported.

### 1.0.1

- The panel lettering is drawn sharp at any size: section titles, larger knob names that say what each one does, buttons labelled on their face and note names on the keys.
- The plugin now shows up in hosts as "Audio Tools AT303", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.0

- First release: a bass line synthesizer with its own sequencer: diode ladder filter, accent and slide, an acid pattern generator, 16 modifications and an Inspect view.

## Pallor

### 1.0.2

- 46 factory presets are 0.6 to 7.1 dB quieter (2.9 dB median) so that their peaks stay below -1 dBFS; 25 of them reached 0 dBFS and the output ceiling flattened them. Their sound is the same.
- The host's reset (an Audio Unit before a render) starts from a clean state, like preparing the plugin again.
- Manual: the preset levels, and why REAPER lists every factory preset twice.

### 1.0.1

- MIDI out now leaves as late as Pallor's audio (its latency), so a synth or a MIDI recording fed from Pallor is on time instead of 1.6 ms early.
- Manual: which controls to add with Configure in Ableton Live (Live keeps 128 of Pallor's 463 parameters), factory presets in Live's browser, and the VST3 for MIDI out in Live and REAPER.

### 1.0.0

- First release: a drum machine for dark wave, coldwave, post-punk, EBM, synthpop, goth rock, industrial, new beat, italo, witch house, trip-hop and dark ambient.
- Sixteen voices, each with an analog engine (44 circuit models) and an 80s digital engine (8-bit companding, clock pitch, 12-bit samplers) with eight built-in kits and your own samples.
- Step sequencer: 16 patterns with A, B and Fill, up to 64 steps, probability, ratchets, flams, nudge, nine conditions, polymeter, swing per pattern and a song chain.
- Gated, nonlinear and reverse rooms, plate, spring and hall; tape, BBD and 12-bit echoes with chorus, ensemble, flanger and phaser; lo-fi, tape and glue on the master.
- Six extra stereo outputs, MIDI in and out, drag a pattern into the DAW as MIDI, 65 presets in 13 genres and a manual in English and Spanish.

## Thrum

### 1.0.3

- The pickup selector on the guitar picture moves with the Pickups control: five positions on the three-single-coil guitar, three on the others. Suggested on GitHub (#3).

### 1.0.2

- The Amp / Cab page dims the amplifier's models and controls while the amplifier is off, the chosen model in dark amber, and the cabinet's while the cabinet is off. Suggested on GitHub (#2).
- The Play page dims what the current play mode does not use: the chord settings in the melody modes, the strum pattern outside Strum, the picking pattern outside Fingerpick, and legato and fingering in the chord modes. Suggested on GitHub (#5).
- The Pedals page dims the controls of a pedal that is off, and the delay's free time or sync division, whichever Sync is not using.
- Dimmed controls still work, so you can set them up before you switch.
- thrumrender --snapshot takes --set "id=value,..." to fix parameters before the capture.

### 1.0.1

- Strum and picking patterns follow the DAW's loop: every pass plays the same strokes (before, the first strokes after a loop jump could go missing in REAPER).
- No stuck note after bypassing Thrum in REAPER (REAPER does not call a bypassed plugin).
- MIDI out now leaves as late as the guitar's audio (its latency), so doubling instruments and recordings are on time instead of about 1 ms early.
- The amp's and the cabinet's switches are called Amp On and Cabinet On in the host's parameter list (before, two parameters were called Amp and two Cabinet).
- Manual: the VST3 for MIDI out in Live and REAPER; factory presets in Live's browser.

### 1.0.0

- First release: an electric guitar by physical modelling, with no samples.
- Six guitars (three single coils, two humbuckers, semi-hollow, hollow jazz, baritone, seven-string) with waveguide strings, real pickup positions and the passive circuit; nine tunings and four gauges.
- A guitarist inside: every note on a real string and fret, smart legato with hammer-ons, pull-offs and slides, chords voiced like a guitarist, 32 strum and 11 fingerpicking patterns with strums centred on the beat, ten articulations, keyswitches, MPE and MIDI out.
- Thirteen reorderable pedals, four tube amps with Auto level, and a cabinet with two movable microphones or your own impulse responses up to 3 s; a DI output for re-amping.
- A Stage editor with the guitar, pedals and amps rendered in 3D, a live fretboard, an Inspect view, 69 presets and a manual in English and Spanish.

## AT330

### 1.0.0

- First release: strings, choir and a ten-band vocoder with a four-BBD ensemble, recreated from the service documentation of a 1979 string, choir and vocoder keyboard.
- The original's tone generation: a top-octave divider with every note phase-locked, the measured 8' and 4' waveforms, strings at 4', a choir of male 8', male 4' and female 4' voices through a fixed seven-filter formant bank, and a single envelope per section that re-attacks the whole chord on every key (Classic).
- A vocoder with ten bands from 200 Hz to 6 kHz through the plugin's audio input (sidechain): Hold, a consonant path, direct mic, and the carrier from the keys, from an external signal on the right channel, or both.
- The ensemble of four bucket-brigade delays with the LFO rates measured on the original, a BBD vibrato with its delay, and a Pitch Shift that bends down in Auto or Manual.
- Extras the original did not have: per-key envelopes (Poly, the default), velocity, Freeze, formant shift, vocoder response, pitch bend both ways, mod-wheel vibrato, a movable split, a switchable strings ensemble and a plate reverb.
- A rendered panel in oiled walnut with every knob and tablet, the band display and the keyboard; an Extended page; 45 presets and a manual in English and Spanish.

## DeviceNTI V

### 1.0.2

- The preset bar: the next-preset arrow was hidden under the LEARN button. The preset box now sits between the title and the buttons, so both arrows show and work, also with a page open.

### 1.0.1

- Renamed to DeviceNTI V; projects from 1.0.0 load unchanged, and the presets you saved stay in the preset browser.
- The Swing parameter (the SWING knob, CC 9 and automation) now swings the sequencer; in 1.0.0 every pattern played straight. The 50 factory presets written with swing (52 to 60 percent) now play with it; the seven sound demos are straight and sound as before.
- Arpeggiator: a chord pressed on a step plays its first, lowest note on that step and then goes up in order; releasing on a step no longer adds a note.
- Tempo changes in the middle of an audio block (REAPER tempo markers) no longer cut the sounding notes as if the transport had jumped.
- Tracks that double their notes to MIDI out now send the right note-offs for notes you play in: in chord mode each chord note goes out (it used to send the key three times and leave notes hanging), with Thru on a key goes out once, and a KIT key on a GM alias gets the lane note's note-off.
- Song mode (SONG page) is now saved with the project.
- Manual: the default KIT lane notes in the MIDI in section are 36, 38, 39, 42, 46, 45, 50 and 70 (not 36 to 43).
- Manual: Live's MIDI From passes every MIDI channel (there is no channel choice), and MIDI out in Live and REAPER needs the VST3 (they ignore an Audio Unit instrument's MIDI output).
- Manual: in REAPER, stopping playback or the end of a MIDI item sends CC 0 for the CCs the item used, which moves the knobs mapped to them; what to do about it.
- Manual: in Ableton Live, click Configure to put DeviceNTI V's parameters on the device panel (Live fills it by itself only for plugins with 64 parameters or fewer).

### 1.0.0

- First release: an original FM groovebox for downtempo, trip hop, acid jazz, ambient and dark ambient, one orange unit you play and program from its panel.
- Four tracks, each a four-operator FM voice in eight algorithms with a sub layer, noise, a saturating filter, drive and fold, a drum machine of eight FM lanes with choke groups, or a MIDI track that plays an external synth.
- A 64-step sequencer with 16 patterns: step locks on almost every parameter, conditions and probability, micro timing, retrigs, slides and ties, per-track length, speed and swing, a song chain and a direct jump between patterns.
- Chord mode with scale-aware chords, voicings and inversions, eight chord memory slots you record by holding CHORD and playing, a strum and an arpeggiator; MIDI in from a controller with a fixed CC map, MIDI learn and CC feedback, and MIDI out to drive other instruments.
- One insert per track (overdrive and fold, bitcrush and lo-fi, chorus, phaser, ring modulator, a comb tuned to the pattern root), AGE tape drift, a dub-ready delay and a spring, plate, hall or void reverb with freeze and shimmer, and a master bus with tape, glue, duck and a limiter.
- The unit rendered in 3D with every knob, key, LED and screen working, back pages for everything else, 82 presets in banks for each genre (seven of them are the sound demos) and a manual in English and Spanish.

## Orrery

### 1.0.7

- Satellites stay in sync when the host prepares the plugin again at the same sample rate, as REAPER does before every offline render: the satellite no longer leaves its drone hanging without a note-off and attacks it again one to nine buffers late.
- When the transport starts, a satellite places itself by the song position even if it was out of step with the transport stopped (REAPER with anticipative FX): its first notes come out on the same samples as the Main's, once, with no zero-length notes.
- A satellite that loses sync in the same buffer in which it started a note no longer leaves that note hanging.
- Manual: why REAPER lists every factory preset twice.

### 1.0.6

- With Clock on Host, starting the DAW transport starts Orrery and stopping it stops Orrery; the Play button follows. Play with host stopped still plays at Orrery's own tempo. The session fades in only when the transport starts at the beginning of the song.
- The same variation now plays the same notes from the same song position whatever the buffer size, a pre-roll or what played before the transport started, in playback and in offline renders (before, REAPER renders changed with the buffer size).
- Satellites stay in sync when the host processes tracks out of step (REAPER's anticipative FX, offline renders): no more floods of very short notes.
- A duplicated Orrery track becomes a satellite on the next free lane instead of copying the original's role.
- Without track names (Ableton Live sends them only when you rename a track) the Main lists its satellites by lane.
- A new Orrery starts as its first preset, First Light, as the host's program list says; about 2,000 unused "MIDI CC" parameters are gone from the VST3.
- A hidden editor (Ableton Live keeps it alive) no longer animates or repaints.
- Manual: REAPER and Live need the VST3 for MIDI out; factory presets in Live's browser.

### 1.0.5

- Main and satellites: with the new default role, Auto, the first Orrery in your set is the Main and every Orrery you add becomes a satellite that plays one lane of it on its own track, note for note. In Ableton Live each synth now simply takes its MIDI from one satellite.
- A satellite has a compact page: which lane of the Main it plays (click to change, Shift-click for several), its activity, and Make independent. It follows the Main's Play, presets and settings.
- The Main skips the lanes its satellites play, so nothing doubles, and lists its satellites. Projects from 1.0.4 open as Independent and sound as before; Link still works.
- macOS and Linux: Publish lanes as MIDI ports gives each lane its own virtual MIDI port (Orrery Drone, Orrery Pad...).
- Preview sound has an On/Off button next to Play, and the Simple page says when you are hearing it; satellites start with it off.
- The preview sound's long releases end within the declared tail.

### 1.0.4

- A MIDI port that appears after loading is reopened, and a missing one shows as Not connected instead of vanishing.
- The preview plays on mono tracks; Capture MIDI includes the echoes.
- The preset name shows a * when edited (global settings do not count).

### 1.0.3

- The plugin now shows up in hosts as "Audio Tools Orrery", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.2

- A complete user manual with screenshots, in English and Spanish, built into the plugin (Manual button) and on the website.

### 1.0.1

- Turning the loop on while playing no longer bursts hundreds of notes; Play restarts after a session ends; changing the sample rate keeps the beat.
- A Link follower on another timeline follows the beat instead of holding notes for 90 s; Capture MIDI uses the time actually played.
- Pitch bend and volume recentre when a lane changes channel; lane CCs stay within 0-119; MIDI ports send All Notes Off when they change or close, and notes are never sent early.

### 1.0.0

- First release: a generative MIDI instrument for ambient, dark ambient and drone: eight lanes with their own role and channel, played into your DAW, out to hardware through MIDI ports, or linked between instances.

## Valence

### 1.0.0

- First release: a MIDI arpeggiator with four layers that play the chord you hold, for minimal techno, minimal house, drum and bass, acid, dub and ambient. It plays other instruments; a small preview sound lets you try it alone.
- Each layer has its own length (1 to 32 steps), figure (1/4 to 1/32, straight, triplet or dotted), one of 12 patterns or a Euclidean rhythm, octaves, register, gate, swing, velocity, MIDI channel and mutation, so layers of different lengths drift apart and meet again at the fusion, which Valence predicts and counts in bars.
- Rows on every step: on, velocity, accent, tie, ratchet, probability, octave, a fixed note and a CC value. Complete builds the chord of the scale on one or two held notes; Auto harmony plays a chord walk by itself; Lead and Follow share a chord between instances.
- Deterministic: the same chord, settings and variation number play the same notes to the sample in any host and at any buffer size. Host sync or its own tempo, phrase reset, MIDI clock out and capture of the last minutes as a MIDI file.
- Outputs to the host on one channel or one per layer, direct MIDI ports per layer, and on macOS and Linux each layer as a virtual MIDI port. VST3, Audio Unit, an Audio Unit MIDI FX for Logic, LV2 and standalone app.
- An atom for an interface (the chord as its nucleus, each layer an orbit, every note a photon) that only redraws what moves, six macros, the Layers, Harmony and Outputs pages, 43 presets in seven groups and a manual in English and Spanish.

## Murmur

### 1.0.4

- A render no longer depends on the buffer size or on what played before: preparing the plugin again, or the host's reset before a render, starts from a clean state like a fresh instance (grains, memory, randomness, the LFOs and the reverb). A frozen memory is kept.
- Manual: why REAPER lists every factory preset twice.

### 1.0.3

- A new instance starts on First Murmur, as the host's preset list says, and its saved state no longer changes on its own.
- The output no longer depends on the host's buffer size (the Audio Unit at 64 samples sounded different from 512).
- A hidden editor (Ableton Live keeps it alive) no longer animates or repaints; factory presets show up in Live's browser.

### 1.0.2

- Freeze survives a sample-rate change and reopening the session (the frozen audio is saved with it).
- On a stereo-to-mono track the feedback no longer runs away; delay and reverb no longer replay old tails.
- The mouse wheel turns the knobs; the help line follows the control under the mouse; the preset name shows a * when edited.

### 1.0.1

- The plugin now shows up in hosts as "Audio Tools Murmur", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.0

- First release: a real-time granular effect: up to 128 grains over a 16-second memory, Freeze and Scan, pitch snapped to scales, MIDI Pitch and Gate modes, and a flock view that draws each grain as a bird.

## Halation

### 1.0.3

- A new instance starts on its first preset, Tape Echo 1974, as the host's preset list says.
- The VST3 no longer lists about 2,000 "MIDI CC" parameters in the host; the Resonator still follows MIDI notes.
- Broken Satellite is 4 dB quieter, in line with the other presets.
- A hidden editor (Ableton Live keeps it alive) no longer animates or repaints; factory presets show up in Live's browser.

### 1.0.2

- Long delay divisions are no longer cut short (lines up to 12 s, delay up to 8 s, stutter up to 4 s).
- Stutter stays on the grid and triplets are exact; the pre-delay no longer replays old audio.
- The envelope follower no longer depends on the host buffer size; a repeated note no longer retriggers the resonator.
- The preset name shows a * when edited.

### 1.0.1

- The plugin now shows up in hosts as "Audio Tools Halation", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.0

- First release: a delay and a reverb in one space, with freeze, shimmer, reverse, grains and more across ten modules, and 30 presets.

## Tarnish

### 1.0.3

- A new instance starts on its first preset, Warm Studio Tape, as the host's preset list says.
- Presets no longer clip a mix peaking at -3 dBFS: vinyl tracing distortion no longer throws one-sided spikes (Inner Groove Blues reached +7.7 dBFS), Auto gain also undoes the level change of Bias, and the hottest presets were re-levelled.
- The VST3 no longer lists about 2,000 "MIDI CC" parameters in the host; the tape stop still follows MIDI notes.
- A hidden editor (Ableton Live keeps it alive) no longer animates or repaints; factory presets show up in Live's browser.

### 1.0.2

- No more buzz while the host is stopped; bypass keeps the dry sound in time.
- Tape stop on MIDI no longer gets stuck; synced stop follows tempo changes and lasts up to 10 s; the tail rings out for 4 s.
- Presets no longer overwrite your session settings, and a Mix that one preset set goes back to 100 % on the next.
- The preset name shows a * when edited; the manual explains why Mix halfway phases like a flanger when wow is up.

### 1.0.1

- The plugin now shows up in hosts as "Audio Tools Tarnish", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.0

- First release: tape, cassette, video, vinyl, AM radio and telephone in one plugin, with magnetic hysteresis.

## Plumb

### 1.0.2

- A preset sounds the same whichever one you loaded before: the latency mode, voice or MIDI mode set by one preset go back on the next, and a latency mode you chose yourself stays.
- At 44.1 and 88.2 kHz the delay no longer creeps from one phrase to the next: after each pause the voice comes back at exactly the reported latency.
- A new instance starts on Natural Lead, as the host's preset list says; a hidden editor no longer animates or repaints.
- Factory presets show up in Ableton Live's browser.

### 1.0.1

- Throat and Formant no longer lower the voice: moving the formants keeps the level within 2 dB (it dropped 5 to 9 dB).
- The live note view draws every note again (in some takes it kept clearing itself).
- Hard tune no longer flips between two notes on a vibrato near the midpoint; notes that start with a scoop are corrected naturally.
- MIDI scale stays latched until the next chord; the reported latency is right after reopening a session.
- Compare, the keys, the latency and the preset name follow changes made from the host; the preset name shows a * when edited.

### 1.0.0

- First release: real-time pitch correction for voice, from natural to hard, with latency from 0.67 ms.

## Lacquer

### 1.0.4

- File mode shows a progress bar under the disc with the stage it is working on, the percentage and the seconds elapsed, plus a strip along the top bar.
- Touching a control while a file is open no longer analyses the song again, and the master comes out of the same pass instead of a second one.
- Going back to a setting you already tried (style, intensity, target and ceiling) brings its master back from memory instead of processing it again.

### 1.0.3

- The host's preset list shows the six styles, the same in VST3 and Audio Unit (before: none in VST3, one "Untitled" in AU).
- A hidden editor (Ableton Live keeps it alive) no longer animates or repaints.

### 1.0.2

- Closing the plugin during analysis no longer hangs; touching a control no longer stops Learn.
- Bypass keeps the dry sound in time; file mode no longer overwrites the live plan, A/B or the mode.
- Export and re-render can no longer collide; very large host buffers are handled.

### 1.0.1

- The plugin now shows up in hosts as "Audio Tools Lacquer", so it is easy to find in Ableton Live's browser; saved projects keep loading.

### 1.0.0

- First release: automatic mastering, live on the master bus (Learn listens to your song) or from a file, with A/B at matched loudness and WAV export.

## Audio Tools Launcher

### 1.0.3

- Installs each plugin's factory presets as .vstpreset files in the standard VST3 preset folder, so Ableton Live (which ignores VST3 program lists) shows them in its browser, as do Cubase and Bitwig.
- Updates replace only the factory preset files it installed and Remove deletes only those: presets you saved in the same folders stay.

### 1.0.2

- Copies installed by hand or for another user count for the version check, and an update removes them or tells you where they are.
- Updates are replaced in two steps and rolled back if anything fails.
- Installing for all users hands the queue to the elevated launcher.

### 1.0.1

- Windows: plugins install to the shared VST3 folder that every DAW scans; when that needs permission, it offers to relaunch as administrator or to install for your user only.

### 1.0.0

- First release: one app to browse, install, update and remove every Audio Tools plugin, with pictures and demos, and no account.

---

Korg, MS-20, Roland, SH-101, System-700, Yamaha, FS1R, Moog, Minimoog, Elta Music and SOLAR 42 are trademarks
of their owners. Audio Tools is an independent project, not affiliated with or endorsed by them; the names only
identify the instruments that inspired these recreations.
