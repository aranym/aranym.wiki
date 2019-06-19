### "NF_SHUTDOWN" ###

This is part of basic set of features, that must always be implemented.
Currently it defines following functions:

```
  sub-id 0 - supervisor mode only
  void shutdown(void);
```

Immediately terminate the execution of the emulator, with no user
interaction.


```
  sub-id 1 - supervisor mode only
  void reboot(void);
```

Perform a (warm-)reboot of the emulator, with no user
interaction.


```
  sub-id 2 - supervisor mode only
  void coldreboot(void);
```

Perform a (cold-)reboot of the emulator, with no user
interaction.

```
  sub-id 3 - supervisor mode only
  void poweroff(void);
```

Poweroff the machine, with no user
interaction. Usually the same as shutdown().

```
  sub-id >3 - supervisor mode only
```
Unknown sub-ids will return an code of 0. Note that
all other functions will not return to the caller,
so the pure fact that the function returns already
indicates an error.
