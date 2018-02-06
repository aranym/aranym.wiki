# JPEG image decoder #

If you know Brainstorm's JPEG DSP decoder for Falcon, you know it is
much faster to decode JPEG images than poor Falcon 030/16 MHz cpu. With
this driver, it is the host cpu that will decode the image for your
Atari applications. Just install 'nfjpeg.prg' in the AUTO folder to run
it at your system's boot. This program is TOS resident, so it must be
run before MiNT kernel.

