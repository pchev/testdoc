---
title: Automated sequence
parent: Tutorial
nav_order: 7
---

# Tutorial 7. Automated sequence

A [sequence](sequence) allows you to fully automate the imaging. At the
sequence tab you can specify all the steps required for unattended
operation.  
This sequence example will first image the objects M13 and M92, then
wait for dawn to take some sky flat.

<img src="media/tool_sequence.png" data-query="?250"
width="250" alt="tool_sequence.png" />

Attached to the M13 and M92 objects is the same LRGB-4H plan specifying
24 images using a luminance filter (L), 8 images using a red filter (R)
and finally 8 images using a blue filter (B). All images with an
exposure of 300 seconds and the total duration of the plan is around 4
hours.  
After that it wait for the dawn to take a series of sky flat.

When all is finished it can park the telescope and warm the camera or
run other script to close the dome and power off the observatory.

Running this sequence should keep the equipment unattended busy for
around 8 hours.

The current implementation support only sequential processing of the
targets, with options for repeating or skipping some target.

To take full advantage of this automation you need to configure and test
individually:

    *all the previous [[the_program_screen|tutorial pages]]
    *the [[preferences#sequence|global sequence]] options
    *the [[preferences#camera|camera]] options
    *the [[preferences#astrometry|astrometry resolver]] for plate solving and the [[preferences#slew|slewing]] options
    *the [[preferences#focus|focuser]] and [[preferences#auto-focus|autofocus]] options and [[focuser_calibration|calibration]]
    *the [[rotator]] connection and calibration.
    *the [[preferences#autoguider]] connection and preferences
    *the [[preferences#planetarium]] connection to help to set the object coordinates
    *the [[preferences#meridian|automated meridian flip]] options
    *the [[preferences#flat|flat automatic exposure]] options
    *the [[preferences#weather_station|weather station]] options
    *the [[preferences#safety_monitor|safety monitor]] options

**And most important you must be sure your telescope mount and all the
equipment include a way to protect themselves against an unwanted
operation. This include hardware slew and tracking limit on the mount.**

You can read more on how to edit a sequence in the specific
[sequence](sequence) page.

[Next tutorial \>\>](video_tutorial)
