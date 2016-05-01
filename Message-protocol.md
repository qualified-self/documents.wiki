# Rationale

* On laptop-based systems there are two standards that are used in media art: MIDI and OSC
* However on Arduino and other embedded systems there is no equivalent: there are a bunch of protocols (it is messy)
* This is a challenge that we could address: a standard communication protocol for embedded devices

# Proposal

A simple, flexible protocol inspired from OSC that would allow 3 modes: ASCII (more expressive, less efficient, for debugging), binary (less expressive, faster), binary + checksum (like binary but more robust).

# Format

Each message reads as follow:
```<cmd>[arg1][arg2]...[argN][checksum]<end>```

* ```<cmd>```: single byte, determines both the message *mode* and a user-defined *command* which is represented as a single ASCII letter char in \[A-Za-z\]
  * in ASCII mode ```<cmd>``` is the command char itself
  * in binary modes ```<cmd>``` should give the info about the mode + the command (compressed) (TO BE REFINED)
* ```[argX]```: argument to the command, size may vary depending on type
* ```[checksum]```: checksum (for the binary+checksum mode)
* ```<end>```: single byte, marks the end of the message