#First steps
* I did not find the software intuitive at all. The first thing that I can add are triggers, which seem to be useless on their own. Then I tried adding circular timelines. I was not able to find how to move these elements after adding them. Clicking on an existing element just adds another one.
* From what I understand it allows to create timelines and triggers using graphical shapes. There are cursors that navigate along the lines of the shapes and activate triggers when they touch them.
* The software has an OK design: minimalistic yet has some personality. But it could be much better.
* One thing that could be improved is adding anti-aliasing to the shapes.
* By pressing SHIFT and dragging the mouse it opens a select box but it does not seem to select anything.

#Philosophy
* Graphical compositional system (inspired by Xenakis' work, mainly targeted at music, but can be used for other media)
* Poly-temporality: it is possible to have cursors move at different pace
* Independent of any particular audio software: interoperable via OSC/MIDI
* Allows real-time composition (ie. you can modify your sketch while it is running)
* Because Iannix cannot do everything they integrated a script language (they use Javascript). This script allows to generate partitions with a lot of objects (ie. to "draw" a lot of things on the screen for you).
* Supports many protocols: OSC, MIDI, UDP, Arduino, Syphon
* Recursivity: Some curves can be used to control the shape of other curves

To ensure the diffusion of the software:
* Crossplatform (Mac, Windows, Linux)
* Free software (GPL3)
* Community (social networks, forum on the website)
* Registered as an organization (legal structure, collects funding, suggests workshops, etc)

#Nice features
* There seems to be an in-house Arduino protocol that looks relatively easy to use. However I am unsure why they did not use anything "standard" such as Firmata.
* There is a "Message editor" which allows you to determine the form of the OSC messages that get sent, which is interesting.
* There is a cursor that allows to control the framerate of the whole application (interesting for adjustments).
* There is a "Message log" that displays all the OSC and MIDI messages that are sent by the system in realtime. Great for debugging.