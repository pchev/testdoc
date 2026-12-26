---
title: Image preprocessing
parent: Scripts 
nav_order: 5
---

# Image preprocessing

It is possible to use scripts to preprocess the new images automatically
for example at the end of the nightly sequence.  
There is standard script you can use directly or if you have very
specific needs you can modify them to make your own. This page describe
this standard scripts in more detail.

## Using Siril

[Siril](https://www.siril.org/) is a powerful image processing software
that can be automated with it’s own scripting language. You need at
least the version 1.3.4 to use this scripts.  
Just install the latest version for your system, no specific
configuration in Siril is need.

Install the scripts from the menu [Edit](install_script), select the
line with “siril.pkg” and click Download.

You can select the following from any CCDciel script selection box:

- **siril_bias** : Process the bias files and produce the master bias.
- **siril_dark** : Process the dark files and produce the master dark.
- **siril_flat** : Process the flat files and produce the master flat,
  one per filter if it apply.
- **siril_light** : Preprocess all the light frame using the master dark
  and flat.
- **siril_light_color** : Preprocess all the color light frame using the
  master dark and flat.

You need to follow a standard scheme for the file and folder name,
otherwise the script will not work.  
In the [file preferences](preferences#files) you **must** set the
following:

- **Separator** must be **\_**
- **FITS file extension** must be **.fits**
- For **File name option** you must check only “Object name” and if
  using a filter wheel also set “Filter”. It is very important that
  “Date(UT)/Sequence” and any other option remain unchecked.
- For **Folder name options** you must check only “Subfolder by frame
  type”. It is very important that any other option remain unchecked.

<img src="media/filename1.png" data-query="?250" width="250"
alt="filename1.png" />
<img src="media/filename2.png" data-query="?250" width="250"
alt="filename2.png" />

After you run the script you can look at the log file created in the
CCDciel [Capture folder](preferences#files). This file show all the
Siril operations and messages.

------------------------------------------------------------------------

### Usage requirement

As it is not possible to make standard script that adapt to every use
case you must be careful of the following condition before to use them:

- Follow the file and folder naming convention.
- All the light frames must be taken on the same condition with respect
  to the temperature, gain and exposure time.
- The dark must correspond to the light exposure condition.
- The master flat is mandatory. If you not want to use a flat, create a
  fits file filled with a uniform value.

### Take and process Bias

The following descriptions will use a [sequence](sequence) as an
example, but you can do the same by using directly the
[Capture](capture) and the [script](script) tools.

First create a plan to take the bias frames:

<img src="media/bias_plan.png" data-query="?600" width="600"
alt="bias_plan.png" />

Then create a sequence to run this plan and preprocess the bias:

<img src="media/siril_bias1.png" data-query="?250"
width="250" alt="siril_bias1.png" />

After you run this sequence you find in the Bias directory every
individual bias frame and the processed master bias:

<img src="media/siril_bias2.png" data-query="?200"
width="200" alt="siril_bias2.png" />

With a cooled camera you probably not make bias every day, so just keep
the file Master_Bias.fits in place so it can be used by the other
processing operation.

------------------------------------------------------------------------

### Take and process Dark

Same as for the bias, create a plan to take the dark frames:

<img src="media/dark_plan.png" data-query="?600" width="600"
alt="dark_plan.png" />

Then create a sequence to run this plan and preprocess the dark:

<img src="media/siril_dark1.png" data-query="?250"
width="250" alt="siril_dark1.png" />

After you run this sequence you find in the Dark directory every
individual dark frame and the processed master dark:

<img src="media/siril_dark2.png" data-query="?200"
width="200" alt="siril_dark2.png" />

With a cooled camera you probably not make dark every day, so just keep
the file Master_Dark.fits in place so it can be used by the other
processing operation.

------------------------------------------------------------------------

### Take and process Flat

It is required the Master_Bias is available before you can run this
script.  
We have more options to make the flat frames because it depend if we use
a flat panel or sky flat, and if we use a filter wheel or not.  
To use a flat panel just create a plan as for the dark but select “Flat”
for the type.

<img src="media/flat_plan.png" data-query="?300" width="300"
alt="flat_plan.png" />

Then create a sequence to run this plan and preprocess the flat.  
To use a sky flat add an automatic dusk or dawn [Sky
Flat](sequence#add_an_automatic_twilight_flat) in the sequence.

<img src="media/siril_flat1.png" data-query="?180"
width="180" alt="siril_flat1.png" />

After you run this sequence you find in the Flat directory every
individual flat frame and the processed master flat:

<img src="media/siril_flat2.png" data-query="?200"
width="200" alt="siril_flat2.png" />

As you probably make flat every day a good place to add this processing
is at the end of the sequence, just before to process the light frames.
Or you can use a specific flat sequence you run at the beginning of the
night.

------------------------------------------------------------------------

### Take and process Light

It is required the Master_Dark and Master_Flat are available before you
can run this script.  
Again it depend how you take the flat to chain this process. The
important point is it run once at the end of the night after the flat
are processed.

If you use a flat panel a good solution is to use the Script option in
the [sequence termination options](sequence#termination_options). This
ensure it run only once if you set a sequence repetition or if the
sequence is interrupted at dawn.

<img src="media/siril_light2.png" data-query="?250"
width="250" alt="siril_light2.png" />

If you use a sky flat you can add the script at the end of the sequence
after the flat processing:

<img src="media/siril_light1.png" data-query="?350"
width="350" alt="siril_light1.png" />

After the script is finished you find the dark and flat preprocessed
files for all the objects and all the filters in a new directory
“processed” under the base capture directory. Every file is prefixed by
“pp\_” as Siril do to distinguish them from the original files.

<img src="media/siril_light3.png" data-query="?250"
width="250" alt="siril_light3.png" />

By default this script stop here because at this point you probably want
to review your files and make some selection before to go further.

But if you want it is possible to continue with alignment and stacking.
For that you need to modify the file *template_light.ssf* located in the
CCDciel program directory in scripts/siril.  
On Windows this is “Program Files\ccdciel\scripts\siril”, on Linux this
is “/usr/share/ccdciel/scripts/siril”  
In the file remove the \# in front of the command “register” and
“stack”. If you use a OSC or DSLR camera you also need to add the
options “-cfa -debayer” to the preprocess command to debayer the images
before the registration.

------------------------------------------------------------------------
