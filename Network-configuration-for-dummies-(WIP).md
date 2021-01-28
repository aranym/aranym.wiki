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

This flavour has to be activated by `./configure` option `--enable-bpf-ethernet`. It uses the Mac OS X built-in Berkeley Packet Filter, therefore you won't need to install any other additional drivers. Currently this is the default driver to be used for MacAranym.

This driver has the richest configuration option. Except mandatory `bridge` type (`ptp` is rejected) one can add **one** of the following strings after it:
- `nofilter` -- disable built-in MAC address based packet filter completely. Use only for debugging purposes, can lead to memory leaks.
- `mcast` -- enable multicast MAC address based filtering to pass multicast packets to the Atari side.
- `ip` -- enable IP address based filtering to pass ARP and IP packets to the Atari side.

Apart from that one can add `debug` string to the type to add debugging messages to console output.

Apart from that, it calls an executable called `bpf_helper` which once again must be owned by `root` with the setuid bit set.

## Darwin

Similarly as Cygwin, it relies on the [TUN/TAP driver for Mac OS X](http://tuntaposx.sourceforge.net). It supports only `ptp` type (or to be precise, rejects `bridge` type) and similarly to Linux, it calls a script called `aratapif.sh`. Unsurprisingly, it does the same job as Linux's `aratapif` (actually except calling `ifconfig` it does also a bit more) and I would assume it has comply to the same restrictions (`root` owner and active setuid bit).

Due to the TUN/TAP driver's deprecated status I would assume this is the reason why this flavour is not used anymore.

# Ethernet connection setup

As seen in the previous chapter, one can guess that there are at least two main ways how to connect ARAnyM to your LAN: `ptp` (point to point) and `bridge`. I'll try to explain the basic difference between them and how it all together works.

## Link layer

Except for the Mac OS X target, the heart of ARAnyM's network functionality is so called [TUN/TAP](https://en.wikipedia.org/wiki/TUN/TAP) driver. For ARAnyM's purposes we use the latter (TAP), i.e. tunnelling ethernet (IP layer 2) frames to a user-space program, in our case ARAnyM.

So how does it work? We basically create a tunnel from a real network interface (like `eth0` in Linux) via this TAP interface (like `tap0`) to ARAnyM. So any frame sent to `eth0` also goes to ARAnyM.

ARAnyM doesn't announce its MAC address (specified in the configuration file) to the TAP driver. The filtering is happening on the client OS (Atari) side -- i.e. ethernet frames for ARAnyM MAC address are accepted, otherwise discarded. Same for the host OS (Linux/Windows) side -- ethernet frames for ARAnyM are simply discarded. Mac OS X target has its own packet filter so it works differently and in cooperation with ARAnyM.

## Network layer

OK, so physical transfer has been taken care of, we can send/receive low-level packets (ethernet frames) to and from ARAnyM. What's missing? Creation of IP packets, i.e. we must be able to put ARAnyM's IP address into the game otherwise the client's TCP/IP stack (think [FreeMiNT](https://freemint.github.io/) or [STinG](https://github.com/th-otto/STinG)) couldn't work properly.

So what do we do here is that we create some kind of mini-network consisting of only two nodes - our host (Linux/Windows) IP and client (Atari) IP. Atari IP is set in ARAnyM configuration file (and later in the Atari OS, they must match!), host IP is set in the TAP interface's network properties. Same for the subnet mask.