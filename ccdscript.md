# CCDciel Script

The scripts allow automation of many CCDciel function but also allow to
interact with other component of the observatory. They can be executed
from the [script](script) tool or part of a
[sequence](sequence#add_a_script) or [sequence
termination](sequence#termination_options).

There is also standard script that are executed on defined occasion. You
can find example in the directory ccdciel/scripts/example/ :  
**startup** is executed when the program in launched, even before any
device is connected. This is the place you can automatically start other
program, connect the devices, the autoguider and the planetarium. This
can also be use to automatically start a sequence when the program
start.  
**shutdown** is executed when the program is closed, it can be use to
close other software or power off the observatory.

The scripts can be written using the **Python** or **Pascal**
programming language.  
On Windows, basic Python functionality are provided with CCDciel. But
you can install a full version of Python if you want more functionality
like [Astropy](https://www.astropy.org/). In this case adapt the python
command to use in the [Preferences](preferences#preferences1).  
On system with an ARM processor only the Python language is available.

Both of this language are very powerful and allow for complex tasks, but
this can also be as simple as sending a list of command to different
devices.

Read the [script example](script example) page for a quick start.

The functions specific to the interface with CCDciel are described in a
separate page for [Python](jsonrpc_reference) or
[Pascal](script_reference).

## Script editor

The editor allow to write and test a script from within CCDciel.

<img src="media/scripteditor.png" width="400" />

Use the **Save** button to record your change and return to the main
window.

The top button are related to the debugging function as describe below.

`<div style="page-break-before: always !important;"/>`{=html}

## Script debugger

### Python debugging

<img src="media/script_debug1.png" width="400" />

With Python you can run the script with the green arrow button and see
the printed output. The Stop button is also available to interrupt the
execution.

The Debug button open a separate windows with the [Python debugger
pdb](https://docs.python.org/library/pdb.html) where you can use the
standard Python [debugger
commands](https://docs.python.org/3/library/pdb.html#debugger-commands).

<img src="media/script_debug2.png" width="500" />

### Pascal debugging

<img src="media/script_debug.png" width="400" />

To run the script in debug mode press the green arrow **Run** button.
The program is first compiled.

In case of compilation error, the corresponding row is highlighted in
yellow, and the error message is show in the bottom message area.  
If the compilation finish without error the program start to run and
stop on the first code line of the main procedure. The current execution
position is highlighted in blue.

You can now use the **Step over** button to execute your program line by
line.  
The **Step into** button do the same, except if the current line is a
call to one of your function. In this case **Step into** allow to run
the function line by line, but **Step over** execute the function and
stop at the main program next line.

You can also set a breakpoint on a specific line to jump directly at
this position.  
To set a breakpoint click on the leftmost column to show a red icon.  
Use the Run button to jump to the next breakpoint. The current line is
then highlighted in red.

You can remove a breakpoint by clicking on the red icon or all at at
time with the **Remove all breakpoint** button.

You can display the value of variables when the program is in pause at a
breakpoint or after a **Step over** click.  
Just click on the variable name anywhere in the program source to
display the value in the message area.  
Note this work only for local variables, not for object properties.

You can use the **Pause** button to pause the program execution. This
can be useful to examine the condition of an infinite loop for example.

The **Stop** button terminate the program execution immediately.
