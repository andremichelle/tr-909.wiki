# Introduction
The TR-909 is one of the most iconic drum-machines released 1984. It failed on the market hence only 10000 units were produced. However it laid down the foundation of house and techno music in the late 80s and it still the most recognisable drum-machine to this date.
# Initial State of the Machine
When turned on, the machine initializes itself in the **track-play** state, where you can already play all instruments by clicking one of the 16 the **main-keys**. Since the machine starts with an empty memory, there is not much else to do other than turning some knobs and listen on how they change the sound of each instruments.
# Before You Start
This machine is quite cumbersome to operate. For instance you will find some keys only work depending on the transport state (playing or paused). Also most pattern functions are only available in step-editing mode and not in tap mode. It can be quite frustrating in the beginning, but in general it is not a very complex machine.
# How to Operate
`It is highly recommended to either work with a large multi-touch device or the computer keyboard!`

Depending on your device, you can touch the main- and function-keys simultaneously on large multi-touch devices. For many operations on the machine this is necessary and quite common for devices from that era. On a desktop device you can use keyboard shortcuts, where only the U.S. keyboard-layout is currently supported. Hover over the keys to get a tooltip displaying the key that is associated to that shortcuts.
## Main Keys (16+1 keys)
Those keys are located in the bottom row and support multiple functions, however most prominently used for editing steps. But also to let you input values, modify track sequences, copy pattern and load from tape (not yet emulated). The extra main-key is to complete certain actions or select the total-accent steps.
## Function Keys (Grid - 6 keys)
Those keys usually working together with other pressed keys and only in certain situations. The **SHIFT** key allows you execute alternative functions usually displayed in orange at the bottom of the function keys in the mid-centered row (Track Play, etc..). It also changes the function of the main-keys.
## Function Keys (Row - 14 keys)
Those keys let you change the mode of the machine, be it track/pattern play/write mode or switching banks, displaying the tempo, etc...
## Play / Transport Keys
It is nowadays very unusual to have two buttons for the Playback State. Press Start to play (from start) and Stop/Cont to pause and resume (continue at current position).
## Location of the Keys
![location of keys](https://raw.githubusercontent.com/andremichelle/tr-909/main/manual/keys.png)
## Keyboard Map (QWERTY)
`All keys are also mapped to a QWERTY keyboard.`
![location of keys](https://raw.githubusercontent.com/andremichelle/tr-909/main/manual/keyboard.png)
# Pattern Write Mode
Hold **SHIFT** and press of the Pattern (Group) function-keys (1, 2 or 3). The key starts blinking and the machine is now in pattern-write mode. As long as the machine is not playing, you can select a pattern within the pattern-group with the 16 main-keys. A flashing led on the corresponding main-key shows you which pattern in selected.
## Step Editing
Press **START** to go into the edit mode. You can now use the main-keys to change the state of any of the 16 steps starting with the **BASS DRUM**. To change the instrument, hold **INSTRUMENT-SELECT** and press the corresponding main-key(s). Instruments with accents will cycle through the available step-states (none, normal, accent) rather than simply being on or off. Those instruments also have a special step-state called **FLAM** (double-hit). While holding **INSTRUMENT-SELECT** press both adjacent keys of the instrument. The hihat is again an exception from this rule, where pressing both keys applies to the open hihat instead of **FLAM**.
### Last Step
While holding this function-key, you can change the number of steps of a pattern (maximum is 16) for odd durations by pressing the corresponding main-key.
### Scale
Hit this function-key to cycle through the scalings of a pattern (1/16 is default).
### Shuffle/Flam
Hold this function-key to observe and change the current shuffle amount (1-7) and flam-delay times (9-16) as indicated by the led of the two main-keys for each range. Press a main-key (except 8) while still holding the function-key to change the shuffle amount or flam-delay.
### Clear
In step-editing mode, holding this function-key will clear the _just_ being played step of the currently selected instrument.
## Tap Editing
In this mode, **Last Step**, **Shuffle/Flam** and **Instrument Select** have no effect. You can get some kind of metronome (rim-shot every quarter note), if you toggle the **CYCLE/GUIDE** function-key. _The implementation is not quite final at the moment, so expect to often miss steps._
### Scale
Scale works the same as in step-editing mode.
### Clear
In tap-mode you have to hold CLEAR and press the corresponding main-key for the desired instrument which steps you like to be deleted. As in step-editing mode they will be deleted the moment they got played.
## Copy Pattern
Copying a pattern is strangely reversed to what we are used to nowadays. First make sure the machine is **not** playing. Select a pattern with a main-key you like to **paste** to. Now hold the **SHIFT** key and press the main-key labelled **COPY** and while still holding **SHIFT** you can now switch between different banks, pattern groups and patterns you like to **copy**. While still holding **SHIFT**, hit the ENTER key. You now copied a pattern.

more to come... contact me if you like to help or [google for the original manual](https://www.google.com/search?q=tr-909+manual)