Base directory
==============

Base directory name for each experiment:
```
YYYY-MM-DD-NN

Y: Year
M: Month
D: Day
N: Number (01-99)
```

Inside the directory
====================

Experiment listing
------------------

```
YYYY-MM-DD-NN_Notes.md
```

File in .md format containing notes about the experiments. Template:
```
Basic info
==========
Date:       YYYY-MM-DD
No:         NN
Start time: HH:MM:ss
End time:   HH:MM:ss

Description
===========
Phase 1 (MM:ss) : ...
Phase 2 (MM:ss) : ...
Phase 3 (MM:ss) : ...
...

Notes
=====
(extra notes)

```

SMP files (raw files from the SD card)
--------------------------------------

```
IIFFFFFF.SMP

II: The unique id of the device (eg. S1, S2, S3, ...)
F: The file number (000001-999999)
```

Example: S1000022.SMP

Individual files
----------------

```
II-FFFF_YYYYMMDDTHHMMss.bdf

HH: Hour
MM: Minutes
ss: Seconds
```

Example:
S1-day2-exp2-S1000022_20160331T180402.bdf

becomes:
S1-000022_20160331T180402.bdf


Merged BDF files
================

Files S1,S2,...,Sx are aligned and merged in a single file named:

```
IIIIII...II_YYYYMMDDTHHMMss.bdf

HH: Hour
MM: Minutes
ss: Seconds
```

Example: 
S1S2S3S5_20160331T180402.bdf