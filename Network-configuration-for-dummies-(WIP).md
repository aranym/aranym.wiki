The topic of networking is probably one of the most feared and least explained ARAnyM features. There are numerous text files, hints, forum replies, wiki articles but none of them are really helpful if you don't know where to start. So this guide tries to rectify it, at least a bit.

It has been assembled from ARAnyM source code, all available documentation supplied with ARAnyM itself, the ARAnyM [wiki section on networking](https://github.com/aranym/aranym/wiki/manual#networking) and various distributions like [EasyAraMiNT](https://sites.google.com/site/beebox68k/news/finallythebetaishere) and [AFROS](https://aranym.github.io/afros.html).

Before we begin, let's define two terms: the **host** and the **client**. The former basically means your PC, as you are *hosting* another system inside your PC's operating system. The latter means your Atari running inside ARAnyM, or, from your PC's point of view, the ARAnyM itself.

# Configuration file

By default the networking section in ARAnyM's config file looks like this:

```
[ETH0]
Type = ptp
Tunnel = tap0
HostIP = 192.168.251.1
AtariIP = 192.168.251.2
Netmask = 255.255.255.0
MAC = 00:41:45:54:48:30
```

* `[ETH0]` is the network interface ID. It doesn't have to be necessarily ETH**0**, it is allowed to have up to four virtual network cards named `ETH0` ~ `ETH3`.
* `Type` represent the connection type of given network interface. In other words, how the following interface parameters should be interpreted in host's network setup. The two main values to use here are `ptp` and `bridge`. More on that later.
* `Tunnel` is the virtual network interface name on host through which goes network traffic from ARAnyM to your host network. Usually it is something you choose but it can be also "Local Area Connection 3" (Windows 7) or "Ethernet 4" (Windows 10). It is recommended always using "tapX" here for consistency.
* `HostIP` is the IP address which will serve as the gateway within Atari environment. The exact value and IP range depends on `Type` and your network setup. More on that later.
* `AtariIP` is the IP address which will identify your ARAnyM instance inside and, in some cases, also outside Atari environment.
* `Netmask` is the subnet mask used for `HostIP` and `AtariIP`.
* `MAC` is the MAC address which will identify your ARAnyM instance inside and, in some cases, also outside Atari environment.

# Ethernet connection types

This is one of the biggest sources of confusion and rightfully so -- the supported connection type(s) heavily depends on the operating system used! So a perfectly working configuration on Linux can be failing on Mac OS X for no apparent reason.

There are basically four different flavours which ARAnyM supports. Every one of them supports `Type = none` and `Type =` (nothing) to disable given network interface.

## Linux

This is the most versatile platform. It allows you to specify both types - `ptp` and `bridge`. `bridge` basically opens the `Tunnel` device name and exits. In addition, `ptp` calls an executable called `aratapif` with parameters like this: `aratapif <Tunnel> <HostIP> <AtariIP> <Netmask> 1500`. This translates into a Linux command `ifconfig <Tunnel> <HostIP> pointopoint <AtariIP> netmask <Netmask> mtu 1500 up`. The reason for not calling `ifconfig` directly is that to be able to do that ARAnyM would need to run as `root` what is not desirable.

**WARNING**: `aratapif` has to have the owner set as `root` with active [setuid bit](https://en.wikipedia.org/wiki/Setuid) set (you can do it via `chmod +s /usr/bin/aratapif`). That way ARAnyM can call `ifconfig` as user and still execute it with root privileges.

## Cygwin (Windows)

This is a really simple driver. It relies on the TAP-Win32 driver available in [OpenVPN](https://openvpn.net) package. It just opens the `Tunnel` device and exits. In essence it behaves the same way as Linux's `bridge` mode so it makes sense to put "bridge" here even if the type itself is ignored.

## Mac OS X

This flavour has to be activated by `./configure` option `--enable-bpf-ethernet`. It uses the Mac OS X built-in Berkley Packet Filter, therefore you won't need to install any other additional drivers. Currently this is the default driver to be used for MacAranym.

This driver has the richest configuration option. Except mandatory `bridge` type (`ptp` is rejected) one can add following strings after it:
- `debug` -- add debugging messages
- `nofilter`
- (in case `nofilter` is *not* used) `mcast`
- (in case `nofilter` is *not* used) `ip`

Apart from that, it calls an executable called `bpf_helper` which once again must be owned by `root` with the setuid bit set.

## Darwin

Similarly as Cygwin, it relies on the [TUN/TAP driver for Mac OS X](http://tuntaposx.sourceforge.net). It supports only `ptp` type (or to be precise, rejects `bridge` type) and similarly to Linux, it calls a script called `aratapif.sh`. Unsurprisingly, it does the same job as Linux's `aratapif` (actually except calling `ifconfig` it does also a bit more) and I would assume it has comply to the same restrictions (`root` owner and active setuid bit).

Due to the TUN/TAP driver's deprecated status I would assume this is the reason why this flavour is not used anymore.
