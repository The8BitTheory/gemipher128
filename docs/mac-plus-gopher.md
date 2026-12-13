# Gopher on an emulated Mac Plus

How the TurboGopher footage was made: a Mac Plus in the **Snow** emulator, running **TurboGopher 1.0.8** on
**System 6.0.8**, browsing today's Gopherspace at original speed. Status: December 2026.

The steps are written up from the working session; they were not replayed from scratch in one go.

## What is needed

| Item | Version | Where |
|---|---|---|
| Snow emulator | **1.3.1** (not 1.6.0, see below) | <https://github.com/twvd/snow/releases/tag/v1.3.1> |
| Mac Plus ROM | v3 (checksum `4D1F8172`) | dumped from an own machine; not included here |
| System 6.0.8 | hard disk image | <https://archive.org/details/macintosh-system-6.0.8-hd.tar> |
| MacTCP | 2.0.6 | control panel from System 7.5.3, <https://archive.org/details/system-753> |
| Ethernet driver | DaynaPORT 7.5.3 installer | <https://github.com/PiSCSI/piscsi/wiki/Dayna-Port-SCSI-Link> |
| TurboGopher | 1.0.8b4 | [DiscMaster](https://discmaster.textfiles.com/file/11893/ftp.cc.umanitoba.ca-software-.zip/ftp.cc.umanitoba.ca-software-/mac_network/TurboGopher_1.0.8b4.bin) (MacBinary, 334,848 bytes) |
| Disk Jockey Jr (`djjr`) | 2.0.0 | <https://diskjockey.onegeekarmy.eu/djjr> |
| A second Mac emulator | Basilisk II with System 7.5.3 | to copy files onto disk images |

## Three traps

1. **Snow 1.6.0 breaks Ethernet** ([issue #462](https://github.com/twvd/snow/issues/462)). The driver cannot find the
   adapter; the symptom is "Could not initialize the MacTCP drivers (-1)". The
   [fix](https://github.com/twvd/snow/commit/436df85) was not in any release in December 2026. Use 1.3.1, or a newer
   release that contains the fix.
2. **TurboGopher 2.0.3 crashes** on the emulated Mac Plus ("address error", under System 7.0.1). Version 1.0.8 works.
3. **Some old FTP mirrors hold a truncated 1.0.8b4 `.hqx`** (96 KB). The complete file is about 335 KB.

## Setting it up

Snow cannot import files from the host. Files are copied onto an HFS volume in Basilisk II, and
`djjr convert to-device volume.img disk.hda` turns that volume into a hard disk for Snow.

**System disk**
1. Create an empty 20 MB file, attach it in Basilisk II and initialize it as "Mac HD".
2. Copy the System Folder from the System 6.0.8 image onto it.
3. Copy the MacTCP control panel (from System 7.5.3) into that System Folder.
4. Copy TurboGopher onto the disk. For this setup the MacBinary file was unpacked on the host into Basilisk's shared
   folder with a small script (data fork, resource fork, type and creator).
5. Shut down and convert with `djjr`.

**Driver installer disk** (the installer is picky)
1. Create a 5 MB volume named exactly **DaynaPORT Installer**.
2. Copy the `.hqx` onto this volume and expand it **there**, so that the file dates survive.
3. Move the contents of the expanded folder to the top level of the volume, then convert it with `djjr`.

**In Snow**
1. Mac Plus ROM, system disk at **SCSI 0**, installer disk at SCSI 1, **Ethernet at SCSI 3** (link type NAT).
2. Run the installer, choose Easy Install, restart.
3. Apple menu > Control Panel > MacTCP: select Ethernet, click "More…".
   - Obtain address: **Manually**, class A
   - Gateway: **10.0.0.1**
   - Domain `.` with a DNS server of choice, marked as default (Snow's NAT provides no DNS; ping does not work)
4. Back on the main panel, enter the IP address **10.0.0.2**. Restart and remove the installer disk.

**Browsing**
- Start TurboGopher. After about a minute it reports "Unable to resolve host name": the built-in default server at the
  University of Minnesota no longer exists.
- File > "Another Gopher…": server `gopher.floodgap.com`, port 70.

## For sharp recordings

In the Snow workspace file (`.snoww`, JSON) set `"viewport_scale": 2.0` and
`"scaling_algorithm": "NearestNeighbor"`, and make the window at least 1280×900. The Mac screen is then exactly
1024×684.
