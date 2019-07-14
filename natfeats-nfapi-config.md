### "NF_CONFIG" ###

This is a proposal only, and not implemented yet.

The goal of this extension is to allow emulated systems (eg. EmuTOS)
to query certain configuration parameters, and to store some own
configuration in ARAnyMs config file that is needed during booting,
and thus cannot be accessed before the filesystem is initialized.

```
  sub-ID 0 - user allowed
  long GetVersion(void);
```

Returns the interface version number, currently 0.

```
  sub-ID 1 - user allowed
  long GetValue(unsigned long id);
```

Returns the value of a configuration parameter. ID must be a 4-byte
ascii value (as e.g. used for cookies). IDs who's first character is
a '_' (underscore) are reserved for use by ARAnyM, all others are
reserved for use by the emulated system.

ARAnyM will currently support the following values:

  - '_CPU' (r/o)
    The type of CPU emulated. Only 4 (040) supported so far,
    but other emulators might return different values.
  - '_FPU' (r/o)
    The type of FPU emulated. Only 4 (040) supported so far,
    but other emulators might return different values.
  - '_MMU' (r/o)
    Whether MMU is emulated. Note that this only depends on
    the type of executable being used, and cannot be changed at runtime.
    This value can also be queried by the BOOTSTRAP NatFeat, sub-function #3.
  - '_JIT' (r/w)
    Whether JIT compilation of CPU instructions is supported and active.
    Changing this parameter requires a restart of the emulator.
  - '_JIF' (r/w)
    Whether JIT compilation of FPU instructions is supported and active.
    Changing this parameter requires a restart of the emulator.
  - '_DSP' (r/w)
    Whether DSP emulation is supported and active.
    Currently cannot be changed at runtime in ARAnyM.
  - '_MEM' (r/w)
    The amount of configured ST-RAM, in Megabytes.
    Changing this parameter requires a restart of the emulator.
    (cannot be changed in ARAnyM)
  - '_RAM' (r/w)
    The amount of configured TT-RAM, in Megabytes.
    Changing this parameter requires a restart of the emulator.
  - '_GMT' (r/w)
    Whether gmtime or localtime is in use.
  - '_GMO' (r/o)
    The timezone offset of the host (in seconds east of GMT),
    for the current local time.
  - '_MCH' (r/w)
    The value for the cookie of the same name (for TOS 4.04 only)
  - '_AKP' (r/w)
    The value for the cookie of the same name (for TOS 4.04 only)

Possible error returns:

   - -33 Parameter not found/not known

```
  sub-ID 2 - user allowed
  long SetValue(unsigned long id, unsigned long value);
```

Set the value of a configuration parameter. ID is like in GetValue above.
For IDs reserved for the application, no check is done on the value.
The ID is only checked for being ASCII, care should be taken to use
IDs that are not in use by other applications.

Possible error returns:

   - -33 Parameter not found/not known
   - -36 Access denied (e.g. parameter is readonly) 
   - -38 Permission denied (parameter can only be changed from supervisor-mode)
   - -25 Invalid argument (value not allowed for that parameter)
   - -37 Invalid handle (ID is not ASCII)

```
  sub-ID 3 - user allowed
  long GetNames(unsigned long args[2]);
```

List user defined names & values. ARGS must point to an array of
two 32bit integer values. On entry, the first element must contain
0 (for the first call), or the ID of the last name found.
On return, the first element will be updated with next the name found,
and the second element will contain its value. Returns a negative error
code, if no more values are found.


```
  sub-ID >3
```

Unknown sub-ids will return an error code of -32 (invalid function number)
