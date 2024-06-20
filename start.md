# Documentation

## Tutorial

Start by this tutorial to quickly get an idea how the program work.

-   [The program screen](The program screen)
-   [Connecting the equipment](Connecting the equipment)
-   [Global configuration](Global configuration)
-   [Focusing](Focusing)
-   [Simple capture](Simple capture)
-   [Plate solving](Plate solving)
-   [Automated sequence](Automated sequence)
-   [Video tutorial](Video tutorial)
-   [FAQ](FAQ)

## Reference Manual

This give detailed information on every program aspect. The pages follow
the order of the main menu.

-   [Menu File](File)
-   [Menu Edit](Edit) with the devices and preferences setting
-   [Menu Tools](Tools)
-   [Menu Image](right_click_menu) same as the image right click menu
-   [Menu Display](display) to show the different tool box
-   [Menu Help](Help)
-   [Status bar](Status bar)
-   [CCDciel status](CCDciel status) web page.
-   [Scripting](ccdscript)
-   [JSON-RPC interface](jsonrpc_reference) for Python and other
    software.
-   [Pascal interface](script_reference) for Pascal scripting.
-   [Command line options](cmdline)
-   [Image preprocessing](Image preprocessing)

## Installation

To install the software look at the page corresponding to your computer.

-   [Installation on Ubuntu, Debian](Installation on Ubuntu)
-   [Installation on Linux](Installation on Linux)
-   [Installation on Windows](Installation on Windows)
-   [Installation on macOS](Installation on Mac OS X)
-   [Installation of Hyperleda database](Hyperleda database) (all
    computer)
-   [Compilation](Compilation) of the source code

`<div style="page-break-before: always !important;"/>`{=html}

### External dependencies

You must install this softwares to take full advantage of CCDciel, at
least one in each category:

    ***Equipment driver**
      * [[ASCOM]] or [[INDI]]
    ***Plate solving**
      * [[ASTAP]]
      * [[Astrometry.net]] 
      * [[Star Locator Elbrus]]
      * [[PlateSolve 2]]
    ***Auto-guider**
      * [[https://openphdguiding.org/|PHD2]] or [[https://sourceforge.net/projects/linguider/|Lin_guider]]
    ***Planetarium**
      * [[https://www.ap-i.net/skychart/fr/start|Cartes du Ciel]]
      * [[http://www.hnsky.org/software.htm|Hallo Northern SKY]], need a version more recent than 4.1.5
    ***Image preprocessing**
      * [[https://www.siril.org|Siril]]
    ***Python scripting** 
      * [[Install Python]] for extended scripting capabilities

## Credit

### Tools

CCDciel make use of the following development tools:

-   [Free Pascal](https://www.freepascal.org/) compiler
-   [Lazarus](http://www.lazarus-ide.org) IDE and library
-   [BGRABitmap](http://wiki.freepascal.org/BGRABitmap) component
-   [Synapse](https://www.ararat.cz/synapse) library
-   [WCSTools](http://tdc-www.harvard.edu/wcstools/) library
-   [LibRaw](https://www.libraw.org/) library

### Developer

-   Patrick Chevalley
-   Han Kleijn

The source code is available from
[GitHub](https://github.com/pchev/ccdciel)

## License

    Copyright (C) 2015-2022 Patrick Chevalley, http://www.ap-i.net/ccdciel
      
    This program is free software; you can redistribute it and/or modify it under 
    the terms of the GNU General Public License as published by the Free Software 
    Foundation; either version 3 of the License, or (at your option) any later version.

<https://www.gnu.org/licenses/gpl.html>
