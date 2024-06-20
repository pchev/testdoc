## Pascal language example

Here is the code of a Pascal version of scope_unpark script you can use
to unpark the telescope.

The full script code look as following:

``` pascal
{
  This script unpark the telescope mount
}

var ok,parked: boolean;
    arg: TStringList;
    r: string;
begin

  // telescope connected?
  GetB('TELESCOPE_CONNECTED',ok);
  if not ok then begin
    logMsg('Telescope not connected!');
    exit;
  end;

  // get park status
  GetB('TELESCOPE_PARKED',parked);

  if parked then begin
    getSl('STRL1',arg);
    arg.clear;
    arg.add('OFF');
    r:=cmdArg('TELESCOPE_PARK',arg);
    if r<>msgOK then logMsg('Telescope park: '+r);
  end
  else begin
    logMsg('Telescope already unparked');
  end;
end.                                            
```

Take a look at each part in detail:

``` pascal
{
  This script unpark the telescope mount
}
```

Is a comment, you can use // {..} (\*..\*) to enclose your comments.

------------------------------------------------------------------------

``` pascal
var ok,parked: boolean;
    arg: TStringList;
    r: string;
```

Define the variable we use later in the script.  
Important variable type are: integer, double, string, boolean.  
The Tstringlist type is use here to send a command argument to CCDciel.

------------------------------------------------------------------------

`<div style="page-break-before: always !important;"/>`{=html}

``` pascal
  begin
```

The start of our script.

------------------------------------------------------------------------

``` pascal
GetB('TELESCOPE_CONNECTED',ok);
```

We ask CCDciel about the status of a boolean variable to know if the
telescope is connected, the result is in our variable ok.

------------------------------------------------------------------------

``` pascal
  if not ok then begin
    logMsg('Telescope not connected!');
    exit;
  end;
```

We test the result of the previous command, ok is true if the telescope
is connected, so we add the negation "not" to test for "not connected".
If the result of the test "not connected" is true we execute the code
block starting at "begin" up to the corresponding "end", this write a
message in the log and exit the script.

------------------------------------------------------------------------

``` pascal
GetB('TELESCOPE_PARKED',parked);
```

We continue and we do the same to check if the telescope is parked, with
the result in our parked variable..

------------------------------------------------------------------------

``` pascal
    if parked then begin
```

We test if the telescope is parked, in this case we can unpark.

------------------------------------------------------------------------

``` pascal
GetSL('STRL1',arg);
arg.clear;
```

Request a TStringList object identified by STRL1. We clear any data that
may stay in the object. We need this TStringlist to pass argument to a
CCDciel command.

This code is using the CCDCiel specific [GetSL](script_reference) to
access a global stringlist. An alternative way for getSL is the create a
stringlist in standard Pascal as follows:

    arg:=TStringList.Create;
    arg.clear;

end at the end of the program free it:

    arg.Free;

------------------------------------------------------------------------

``` pascal
    arg.add('OFF');
    r:=cmdArg('TELESCOPE_PARK',arg);
```

Add the argument 'OFF' for the command and execute 'TELESCOPE_PARK'
'OFF'. This effectively unpark the telescope and the result is in
variable r.

------------------------------------------------------------------------

``` pascal
if r<>msgOK then logMsg('Telescope park: '+r);
```

We test the result is different than msgOK, in this case we write a
message to the log to show the error from the driver.

------------------------------------------------------------------------

``` pascal
 end.
```

The end of the script.
