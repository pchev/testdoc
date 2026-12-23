# Documentation index

## Tutorial

Start by this tutorial to quickly get an idea how the program work.

- [The program screen](the_program_screen)
- [Connecting the equipment](connecting_the_equipment)
- [Global configuration](global_configuration)
- [Focusing](focusing)
- [Simple capture](simple_capture)
- [Plate solving](plate_solving)
- [Automated sequence](automated_sequence)
- [Video tutorial](video_tutorial)
- [FAQ](faq)

## Reference Manual

This give detailed information on every program aspect. The pages follow
the order of the main menu.

- [Menu File](file)
- [Menu Edit](edit) with the devices and preferences setting
- [Menu Tools](tools)
- [Menu Image](right_click_menu) same as the image right click menu
- [Menu Display](display) to show the different tool box
- [Menu Help](help)
- [Status bar](status_bar)
- [CCDciel status](ccdciel_status) web page.
- [Scripting](ccdscript)
- [Script reference](jsonrpc_reference) for Python and other software.
- [Command line options](cmdline)
- [Image preprocessing](image_preprocessing)

## Installation

To install the software look at the page corresponding to your computer.

- [Installation on Ubuntu, Debian](installation_on_ubuntu)
- [Installation on Linux](installation_on_linux)
- [Installation on Windows](installation_on_windows)
- [Installation on macOS](installation_on_mac_os_x)
- [Installation of Hyperleda database](hyperleda_database) (all
  computer)
- [Compilation](compilation) of the source code

\<WRAP pagebreak /\>

### External dependencies

You must install this softwares to take full advantage of CCDciel, at
least one in each category:

    ***Equipment driver**
      * [[ASCOM]] or [[INDI]]
      * [[https://www.openastro.net/docs/intro|Alpaca bridge]]
    ***Plate solving**
      * [[ASTAP]]
      * [[Astrometry.net]] 
      * [[PlateSolve 2]]
      * PlateSolve 3
    ***Auto-guider**
      * [[https://openphdguiding.org/|PHD2]]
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

- [Free Pascal](https://www.freepascal.org/) compiler
- [Lazarus](http://www.lazarus-ide.org) IDE and library
- [BGRABitmap](http://wiki.freepascal.org/BGRABitmap) component
- [Synapse](https://www.ararat.cz/synapse) library
- [WCSTools](http://tdc-www.harvard.edu/wcstools/) library
- [LibRaw](https://www.libraw.org/) library

### Developer

- Patrick Chevalley
- Han Kleijn

The source code is available from
[GitHub](https://github.com/pchev/ccdciel)

## License

    Copyright (C) 2015-2025 Patrick Chevalley, http://www.ap-i.net/ccdciel
      
    This program is free software; you can redistribute it and/or modify it under 
    the terms of the GNU General Public License as published by the Free Software 
    Foundation; either version 3 of the License, or (at your option) any later version.

<https://www.gnu.org/licenses/gpl.html>
