### "NF_EXIT" ###

This is an extension to the NF_SHUTDOWN feature, mainly
used for automated testing. It is implemented by ARAnyM
and Hatari.

```
  sub-id 0 - user allowed
  void nf_exit(int32 exitval);
```

Immediately terminate the execution of the emulator, with no user
interaction. `exitval' is passed as exit status to the host.
If that function is not available, behaves the same as shutdown().

Note that Hatari, unlike shutdown(), allows this to be called also from
user mode.



```
  sub-id >=1 - user allowed
```
Unknown sub-ids will return an code of 0. Note that
all other functions will not return to the caller,
so the pure fact that the function returns already
indicates an error.
