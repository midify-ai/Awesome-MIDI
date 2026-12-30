# Awesome MIDI

> Useful tools and resources for making, editing, playing, and understanding MIDI.

A curated list for musicians, producers, and curious tinkerers. Find a tool for a particular job, learn how MIDI works, or discover something new to try.

## Contents

- [Learning MIDI](#learning-midi)
- [Audio to MIDI](#audio-to-midi)
- [Editing and sequencing](#editing-and-sequencing)
- [Players and visualizers](#players-and-visualizers)
- [Notation and practice](#notation-and-practice)
- [Routing and mapping](#routing-and-mapping)
- [Monitoring and SysEx](#monitoring-and-sysex)
- [SoundFonts and synthesis](#soundfonts-and-synthesis)
- [MIDI collections and datasets](#midi-collections-and-datasets)
- [Specifications and reference](#specifications-and-reference)
- [Icons and assets](#icons-and-assets)
- [Contributing](#contributing)
- [Disclosure](#disclosure)
- [License](#license)

## Learning MIDI

- [SparkFun MIDI Tutorial](https://learn.sparkfun.com/tutorials/midi-tutorial/all) - Illustrated introduction to MIDI devices, connections, messages, and synchronization, with practical examples.
- [Understanding MIDI: A Painless Tutorial on MIDI Format](https://arxiv.org/abs/1705.05322) - Technical tutorial on MIDI messages and file structure for readers who want to understand the bits and bytes behind the scenes.

## Audio to MIDI

Automatic music transcription. Turn audio into MIDI. These tools have different strengths, some may work better than others for a particular recording.

- [Audio to MIDI](https://audiotomidi.online/) - Compare a recording with its transcription at the same playback position and edit notes in a browser piano roll. Single-track conversion and MIDI export are free on device for clips up to 15 minutes. Multitrack transcription requires an account, an upload, and paid credits.
- [Basic Pitch](https://basicpitch.spotify.com/) - Free, open-source transcription from Spotify, with pitch-bend detection and a browser demo. Designed for recordings of a single instrument, including polyphonic playing.
- [MidifyAI](https://midifyai.com/) - Paid web service for multitrack transcription across 27 instrument categories, including drums and vocals, with note velocities. Offers a free transcription preview before purchasing the MIDI download. Maintainer's project; see [disclosure](#disclosure).
- [MuScriptor](https://muscriptor.kyutai.org/) - Free, open-source web transcription from Kyutai and Mirelo. Converts recordings into MIDI, sheet music PDFs, and guitar tabs.
- [YourMT3+](https://huggingface.co/spaces/mimbres/YourMT3) - Free Hugging Face demo of a research model for multitrack music transcription. Hosted GPU availability can affect access.

## Editing and sequencing

- [La Touche Musicale MIDI Editor](https://latouchemusicale.com/en/tools/midi-editor-online/) - Free browser editor for changing notes, timing, velocity, tempo, and tracks without registering.
- [Online Sequencer](https://onlinesequencer.net/) - Browser sequencer with MIDI import and export, built-in instruments, and a community for sharing compositions.
- [Signal](https://signalmidi.app/) - Free, open-source browser editor with a multitrack piano roll, controller editing, SoundFont support, MIDI input and output, and WAV export.
- [Stochas](https://stochas.org/) - Free, open-source MIDI step sequencer for Windows, macOS, and Linux. Uses probability and layered rhythms to create changing patterns.

## Players and visualizers

- [MIDI Toolbox Player](https://miditoolbox.com/player) - Free browser player with adjustable tempo. Everything is done locally in the browser.
- [MIDI Visualizer](https://github.com/kosua20/MIDIVisualizer) - Free, open-source desktop visualizer with customizable colors and effects, plus image and video export. Available for Windows and macOS.
- [MidiViewer](https://midiviewer.io/) - Free browser viewer for inspecting notes, tracks, instruments, and timing in a playable piano roll. Viewing works locally without an account.
- [TuneOnMusic MIDI Player](https://tuneonmusic.com/music-tools/midi-player/) - Free browser player with waterfall-style notes, instrument selection, transposition, and support for loading your own SoundFont. No account required.

## Notation and practice

Hook up your MIDI keyboard and learn to play.

- [Midiano](https://midiano.com/) - Browser piano practice app with waterfall style notes, and generated sheet music. No registration required.
- [MuseScore Studio](https://musescore.org/en) - Free, open-source notation software with MIDI import and export and MIDI keyboard input.
- [Synthesia](https://www.synthesiagame.com/) - Piano practice app that loads MIDI files, displays waterfall-style notes, and supports practicing each hand separately. Free trial with paid additional features.

## Routing and mapping

Connect apps and instruments, send MIDI across a network, or change what a controller does.

- [Bome MIDI Translator Pro](https://www.bome.com/products/miditranslator) - Paid Windows and macOS tool for remapping MIDI messages, building routing rules, and triggering keyboard or mouse actions. Trial available.
- [IAC Driver setup](https://support.apple.com/guide/audio-midi-setup/transfer-midi-information-between-apps-ams1013/mac) - Apple's guide to the virtual MIDI buses built into macOS, for sending MIDI between applications without extra software.
- [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) - Creates virtual MIDI ports to connect applications on Windows. Ports remain available while loopMIDI is running.
- [QjackCtl](https://qjackctl.sourceforge.io/) - Free, open-source connection manager for Linux audio setups, with a patchbay for managing JACK and ALSA MIDI connections.
- [rtpMIDI](https://www.tobias-erichsen.de/software/rtpmidi.html) - Windows network MIDI driver compatible with Apple's network MIDI implementation. Connects applications and devices across a local network.

## Monitoring and SysEx

Inspect, troubleshoot, and monitor MIDI/System Exclusive (SysEx) messages.

- [MIDI Monitor](https://www.snoize.com/MIDIMonitor/) - Free, open-source macOS utility for inspecting incoming and outgoing MIDI messages, including controller data and SysEx.
- [SysEx Librarian](https://www.snoize.com/SysExLibrarian/) - Free, open-source macOS utility for recording, organizing, and sending SysEx files, including synthesizer patch backups.

## SoundFonts and synthesis

SoundFonts are collections of instruments in a single file. GM/GS means they contain all the necessary instruments to render a MIDI file correctly.

- [FluidSynth](https://www.fluidsynth.org/) - Free, open-source SoundFont synthesizer for Windows, macOS, and Linux. Can be used to render MIDI to audio from the command line, or embedded into other applications. GPL licensed.
- [GeneralUser GS](https://schristiancollins.com/generaluser) - Free General MIDI and GS-compatible SoundFont bank by S. Christian Collins.
- [Musical Artifacts](https://musical-artifacts.com/) - Open source website for sharing free music production artifacts. It's a great place to find SoundFonts, both General MIDI compatible and single instrument.
- [Polyphone](https://www.polyphone.io/) - Free, open-source SoundFont editor for creating and editing SoundFonts.

## MIDI collections and datasets

Useful material for studying performances, experimenting with arrangements, and evaluating transcription tools.

- [Groove MIDI Dataset](https://magenta.withgoogle.com/datasets/groove) - MIDI drum patterns recorded from human drummers. Expressive timing and velocity. Contains MIDI, audio, and multiple styles, variations, and fills. CC BY 4.0.
- [MAESTRO](https://magenta.withgoogle.com/datasets/maestro) - Classical piano performances with aligned MIDI and audio, including velocity and pedal data. A MIDI-only download is available. CC BY-NC-SA 4.0 - noncommercial use only.

## Specifications and reference

- [MIDI 2.0](https://midi.org/midi-2-0) - Official overview and specification index covering MIDI Capability Inquiry, Universal MIDI Packets, and the MIDI 2.0 protocol.
- [MIDI Association specifications](https://midi.org/specs) - Official entry point for MIDI 1.0, MIDI 2.0, transports, file formats, and message reference tables. Some downloads require an account or membership.
- [MIDI note numbers and frequencies](https://inspiredacoustics.com/en/MIDI_note_numbers_and_center_frequencies) - Lookup table relating note numbers, note names, and frequencies, using A4 = 440 Hz and middle C = C4.
- [RecordingBlogs MIDI meta messages](https://www.recordingblogs.com/wiki/midi-meta-messages) - Focused reference for events stored in MIDI files, such as tempo, time signatures, track names, and lyrics.
- [RecordingBlogs MIDI reference](https://www.recordingblogs.com/wiki/musical-instrument-digital-interface-midi) - Wiki-style explanations of MIDI messages and file structure, with byte-level examples and links to individual message types.
- [Standard MIDI File format](https://midimusic.github.io/tech/midispec.html) - Unofficial HTML reference covering file headers, track chunks, delta times, meta events, and General MIDI instrument and percussion maps.

## Icons and assets

- [Stage Keys](https://github.com/Beennnn/streamdeck-icons-stage-keys) - Instrument icons for live keyboard setups, including General MIDI program coverage and Stream Deck use. Static and animated variants; licensed under CC BY 4.0.

## Contributing

Suggestions, corrections, and useful additions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) before opening an issue or pull request.

Entries should solve a distinct MIDI-related problem and explain what makes them useful. Free and paid resources are welcome, as long as they add something of interest. Entries are alphabetical within each category, not ranked.

## Disclosure

This list is maintained by the creator of MidifyAI, which is included in the audio-to-MIDI section. The same inclusion criteria apply to that entry and to other tools.

Awesome MIDI is an independent collection and is not affiliated with or endorsed by the MIDI Association.

## License

The original text and curation in this repository are dedicated to the public domain under [CC0 1.0 Universal](LICENSE.md). Linked software, music, datasets, logos, and other third-party assets retain their own licenses and rights.
