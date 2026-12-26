---
title: Command line options
parent: Scripts 
nav_order: 9
---

## Command line options

CCDciel accepts the following options on the command line:

<table>
<thead>
<tr>
<th>Option</th>
<th>Parameter</th>
<th>Function</th>
</tr>
</thead>
<tbody>
<tr>
<td>--basedir<br />
-b</td>
<td>Base directory</td>
<td>The base directory to store all the program configuration and work
files. The default is in the user profile, %LOCALAPPDATA%\ccdciel or
~/.config/ccdciel<br />
Example: --basedir=E:\ccdciel_files , -b E:\ccdciel_files</td>
</tr>
<tr>
<td>--config<br />
-c</td>
<td>configuration file path</td>
<td>Lets you specify the device configuration file to use instead of the
last one you load<br />
Example: --config=default , -c default</td>
</tr>
<tr>
<td>--run_sequence<br />
-r</td>
<td>sequence file path</td>
<td>Automatically connect the devices and run this sequence.<br />
the <a href="ccdscript">startup script</a> is run before to start the
sequence. The camera cooler and the autoguider connection are set
according to the configuration.<br />
Example: --run_sequence=/tmp/seq1.targets , -r /tmp/seq1.targets</td>
</tr>
<tr>
<td>--shutdown<br />
-s</td>
<td></td>
<td>Wait 5 minutes and shutdown the program after the sequence specified
with --run_sequence is finished. This option as no effect if
--run_sequence is not specified.<br />
The sequence <a href="sequence#termination_options">termination
options</a> are run before this option is processed. The <a
href="ccdscript">shutdown script</a> is run after.<br />
Example: --shutdown , -s</td>
</tr>
</tbody>
</table>
