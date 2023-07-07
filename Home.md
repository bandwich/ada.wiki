## MIDI Encodings

MIDI signals are encoded with three bytes: 1 status byte and 2 data bytes. Status bytes have two parts: a category and a channel number (16 possible). Data bytes encode values. There are 7 bits to work with within each byte, as the first bit is used to indicate status or data.

On incoming MIDI, Mixxx can match on the status byte and the first data byte (the controller number), and can link a specific encoding to a provided script function.

### Actions

Currently, Ada encodes actions into MIDI in the following way:

```
cancelNudgeMasterGain: (): MidiMessage => [0x90, 0, 0],
cancelNudgeLevel: (deck: Deck): MidiMessage => [0x91, deck, 0],
cancelNudgeHiEQ: (deck: Deck): MidiMessage => [0x92, deck, 0],
cancelNudgeMidEQ: (deck: Deck): MidiMessage => [0x93, deck, 0],
cancelNudgeLoEQ: (deck: Deck): MidiMessage => [0x94, deck, 0],
cancelNudgeTempo: (deck: Deck): MidiMessage => [0x95, deck, 0],

nudgeVolume: (deck: Deck, val: number): MidiMessage => [0x96, deck, val],
nudgeHiEQ: (deck: Deck, val: number): MidiMessage => [0x97, deck, val],
nudgeMidEQ: (deck: Deck, val: number): MidiMessage => [0x98, deck, val],
nudgeLoEQ: (deck: Deck, val: number): MidiMessage => [0x99, deck, val],
nudgeTempo: (deck: Deck, val: number): MidiMessage => [0x9a, deck, val],
nudgeMasterGain: (size: number, direction: number): MidiMessage => [0x9b, size, direction],

selectPlaylist: (id: number): MidiMessage => [0xa0, 0, id],
selectTrack: (deck: Deck, id: number): MidiMessage => [0xa1, deck, id],
adjustJumpSize: (deck: Deck, size: number): MidiMessage => [0xa2, deck, size],
jumpForward: (deck: Deck, value: number): MidiMessage => [0xa3, deck, value],
jumpBackward: (deck: Deck, value: number): MidiMessage => [0xa4, deck, value],
setTempo: (deck: number, val: number): MidiMessage => [0xa5, deck, val],
adjustLoopLength: (deck: Deck, len: number): MidiMessage => [0xa6, deck, len],
loop: (deck: Deck, val: number): MidiMessage => [0xa7, deck, val],
sync: (deck: Deck, val: number): MidiMessage => [0xa8, deck, val],
play: (deck: Deck, val: number): MidiMessage => [0xa9, deck, val],
mute: (deck: Deck, val: number): MidiMessage => [0xaa, deck, val],
activateHotcue: (deck: Deck, num: number): MidiMessage => [0xab, deck, num],
adjustPosition: (deck: Deck, pos: number): MidiMessage => [0xac, deck, pos]
```

For actions that involve changing a single value in the Mixxx system: 
* The status byte is set with code 0xA, and each action is delegated to its own channel.
* Data byte 1 is used to indicate which deck the action should happen on.
* Data byte 2 is used to encode the value to be set by the Mixxx control.
* Encodings for actions for controls that don't involve a deck simply ignore the deck value.

For actions that involve adjusting a knob:
* The status byte is set with code 0x9. The actions are separated into nudge and cancel actions, to start and stop turning a knob.
* For cancel messages, data byte 1 contains the deck, if needed, and data byte 2 is ignored.
* Nudge messages encode direction and speed into one value (Mixxx provides [helpful](https://manual.mixxx.org/2.3/en/chapters/appendix/mixxx_controls.html#controlpotmeter-controls) small adjustment controls).
* Data byte 2 encodes these parameters in the following way:

    * 0-64: nudge down
    * 64-127: nudge up
    * The nudge action is controlled by a Mixxx timer. For speed, the value within these ranges is remapped to a Mixxx engine timer repeat value such that larger values correspond to shorter repeats. 

### Questions

Ada can also request values from Mixxx. These signals are sent with status 0xb, and Mixxx sends answers back with status 0x8. 

```
gain: (): MidiMessage => [0xb0, 0, 0],
loaded: (deck: Deck): MidiMessage => [0xb1, deck, 0],
position: (deck: Deck): MidiMessage => [0xb2, deck, 0],
volume: (deck: Deck): MidiMessage => [0xb3, deck, 0],
bpm: (deck: Deck): MidiMessage => [0xb4, deck, 0],
duration: (deck: Deck): MidiMessage => [0xb5, deck, 0]
...
```

With this setup, most of the logic for the Mixxx controller is taken care of already. The [controller mapping](https://github.com/bandwich/ada-mixxx-controller/blob/main/AutoController.midi.xml) handles matching on status and controller bytes and also provides a handy group parameter that is used to indicate the exact Mixxx control. The [script (AutoController)](https://github.com/bandwich/ada-mixxx-controller/blob/main/AutoController.js) is responsible for decoding the MIDI representations and directly interacting with the Mixxx engine.

This representation of signals is a work in progress and may require adjustment to more finely tune Ada. It is important that any signals Ada outputs happen on different status codes than any that may Mixxx use, to bypass any interference logic entirely. 

