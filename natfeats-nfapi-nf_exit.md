### "NF_EXIT" ###

This is currently only implemented by Hatari,
and defines following functions:

```
  sub-id 0 - user allowed
  void nf_exit(int32 exitval);
```

Immediately terminate the execution of the emulator, with no user
interaction. `exitval' is passed as exit status to the host.
If that function is not available, behaves the same as shutdown().

Note that Hatari, unlike shutdown(), allows this to be called also from
user mode.

