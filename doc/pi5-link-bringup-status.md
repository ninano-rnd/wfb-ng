# Pi 5 WFB-ng bring-up checkpoint

## Goal and constraints

- TX: Pi 5, Camera Module 3, AWUS036ACH; hostname `g22`, user `ninano`.
- RX: Pi 5, AWUS036ACH; hostname `g23`, user `ninano`.
- RX OS is Desktop. Display received video directly through the RX Pi HDMI.
- Operating country: South Korea (`KR`), explicitly confirmed by the user.
- Preserve management Wi-Fi on `wlan0`. TX SSH has used IPv6 link-local
  addressing; the latest connection used IPv4 `192.168.2.2`. Keep IPv6 enabled.
- Do not disable IPv6, stop NetworkManager globally, or modify the management interface.
- No successful WFB radio/video link test has been reported yet.
- Test environment: indoors, stock antennas on both ends. The temporary RF
  test uses channel 36 (5180 MHz), HT20, without forcing a TX power index.

## Confirmed TX state: g22

- Debian 13 (trixie), aarch64.
- Last running kernel: `6.18.60+rpt-rpi-2712`.
- External adapter MAC: `00:c0:ca:bc:aa:44`, interface `wlan1`.
- TX driver identity `rtl88xxau_wfb` was rechecked successfully during the
  configuration step after the adapter's late reappearance.
- Switching `wlan1` to monitor mode previously succeeded on the current kernel.
- Initial monitor checks used channel 1. The later RF test requested channel
  36 / HT20; the WFB TX process then failed during local transmission.
- Reported txpower is not a measurement of radiated power.

### Driver installation

- Source: `svpcom/rtl8812au`, branch `v5.2.20`.
- Original build directory: `/home/ninano/rtl8812au-wfb.YrLwzo`.
- DKMS package: `realtek-rtl88xxau`, version `5.2.20.2~20190429`.
- Kernel module: `88XXau_wfb`; network driver name: `rtl88xxau_wfb`.
- DKMS installation was confirmed for both `6.18.50+rpt-rpi-2712` and `6.18.60+rpt-rpi-2712`.
- Current module: `/lib/modules/6.18.60+rpt-rpi-2712/updates/dkms/88XXau_wfb.ko.xz`.
- Current vermagic matches `6.18.60+rpt-rpi-2712`, aarch64.
- `update-initramfs` successfully updated `/boot/initrd.img-6.18.60+rpt-rpi-2712` and copied it to `/boot/firmware/initramfs_2712`.
- Earlier post-reboot checks confirmed kernel .60, the adapter bound to
  `rtl88xxau_wfb`, and DKMS installed for .50 and .60. Headers remain present.
- A newer reboot left `wlan1` missing. At the initial diagnostic snapshot,
  `lsusb -d 0bda:8812` found nothing and USB topology showed only root hubs.
  Kernel .60 and its DKMS installation still matched, unlike the older mismatch.
- The user rewrote the persistence files, updated the .60 initramfs, and rebooted;
  `wlan1` was initially still absent. It later reappeared without a reported fix:
  MAC `00:c0:ca:bc:aa:44`, ifindex 6 / wiphy 3, managed mode.
- The USB enumeration delay/disappearance remains unexplained. The user asked
  to proceed; recheck the bound driver before radio setup and investigate if it
  recurs. Do not claim that rewriting the files resolved it.

DKMS override file:

`/etc/dkms/realtek-rtl88xxau-5.2.20.2~20190429.conf`

It sets `MAKE[0]` to a quoted `'make'` command with `-j2`, `ARCH=arm64`,
`CONFIG_PLATFORM_I386_PC=n`, `CONFIG_PLATFORM_ARM64_RPI=y`, and dynamic
`KVER=${kernelver}` / `KSRC=/lib/modules/${kernelver}/build`.

The following TX persistence files were rewritten and their contents confirmed
in the latest troubleshooting output:

- `/etc/modprobe.d/wfb-rtl8812au.conf`: blacklist only `rtw88_8812au`.
- `/etc/modules-load.d/wfb-rtl8812au.conf`: load `88XXau_wfb`.
- `/etc/NetworkManager/conf.d/90-wfb-rtl8812au.conf`: mark only MAC `00:c0:ca:bc:aa:44` unmanaged.

Do not run the upstream `dkms-install.sh`: the inspected script uses different
DKMS identifiers and also disables IPv6 system-wide. Direct DKMS commands were
used instead. `REMAKE_INITRD` deprecation warnings did not prevent installation.
The running kernel reports that module signing is not enabled.

### Camera and media

- Camera Module 3 (`imx708`) is detected by `rpicam-hello --list-cameras`.
- Initial `Unrecognised codec libav` was resolved after guidance to install
  `rpicam-apps-core`, `rpicam-apps-encoder`, and `ffmpeg`.
- A 10-second test produced `camera-test.h264`, about 4.8 MiB, H.264 at 1280x720.
- Requested capture rate: 30 fps; bitrate: 4 Mbps; GOP/intra period: 30.
- `ffprobe` read 291 frames but reported `r_frame_rate=60/1`.
- A `--save-pts` timing check was requested, but no result was supplied.
  Do not assume that the actual frame rate is 60 fps, or that 9 frames were lost.
- The inspected libav encoder reference rejects `--save-pts` with stdout
  output (`-o -`), even with `--libav-format h264`. Use a separate `.h264`
  file recording for the timing check, not the SSH streaming test.
- GStreamer checks succeeded for `fdsrc`, `h264parse`, `rtph264pay`, and `udpsink`.
- The user confirmed successful live-camera display through the management SSH
  test: TX `rpicam-vid`/libx264 stdout to RX `h264parse`/`avdec_h264` and HDMI.
  This validates the media path, not WFB/RTP transport or final link latency.

### WFB-ng application package

- Source repository: `https://github.com/ninano-rnd/wfb-ng.git`.
- Branch: `release-26.11`.
- Build directory: `/home/ninano/wfb-ng-build.pTBLzC`.
- `make -j2 deb` succeeded as an unprivileged user.
- Built package:
  `/home/ninano/wfb-ng-build.pTBLzC/deb_dist/wfb-ng_26.11.16.42392-0~trixie_arm64.deb`.
- Package installation is confirmed: `install ok installed 26.11.16.42392-0~trixie`.
- `wfb-server`, `wfb_tx`, and `wfb_rx` are available under `/usr/bin`.
- All six units are confirmed masked after reboot: `wifibroadcast.service`,
  `wifibroadcast@.service`, `wfb-cluster.service`, `wfb-cluster-node.service`,
  `wfb-cluster-manager@.service`, and `rtsp@.service`.
- No matching loaded units were listed. The vendor PRESET column saying enabled
  does not override the actual masked state.
- Do not unmask/start radio services until keys, video-only profiles, country,
  permitted channel, and both endpoints are configured.
- One matched key pair was generated on TX with `wfb_keygen` using random seed
  generation, and the receiver key was copied to RX over SSH.
- TX `/etc/drone.key` and RX `/etc/gs.key` were both confirmed as 64-byte files,
  mode 600, owner/group root:root. This confirms installation, not a radio test.
- Private pair directory on TX: `/home/ninano/wfb-keys-g22-g23`.
  Preserve it securely; do not rerun key generation or overwrite the pair.
- `/etc/wifibroadcast.cfg` now contains the video-only profile on each node.
  Services remain masked while the RF channel/power setup is finalized.
  Never request or print secret key contents.

## Confirmed RX state: g23

- Debian 13 (trixie), aarch64, Desktop.
- Post-reboot kernel: `6.18.50+rpt-rpi-2712`, aarch64.
- Latest USB check detects `0bda:8812`, AWUS036ACH / RTL8812AU, at USB 5000M.
  An earlier query showed no adapter, but this is superseded by the latest output.
- External adapter MAC: `00:c0:ca:bc:aa:45`, interface `wlan1`.
- Fresh post-reboot checks confirm kernel .50, `wlan0` up, and the external
  MAC ending in `45` still on `wlan1` with driver `rtl88xxau_wfb`.
- After reboot, `wlan1` is down/managed, ifindex 4 / wiphy 1, and NetworkManager
  reports `10 (unmanaged)`. This is expected while WFB services remain masked.
- Monitor mode was confirmed after a retry, on channel 1 / 2412 MHz, 20 MHz.
  This is not the final operating channel.
- A later query after GStreamer installation showed managed mode again, with
  ifindex 6 / wiphy 4 instead of the previous ifindex 5 / wiphy 3.
- The user subsequently reported rebooting g23. The exact timing relative to
  those samples is unclear; do not assume spontaneous USB failure or blame
  NetworkManager. Managed mode after reboot is expected until initialized.
- Current kernel header Makefile is present.
- DKMS build/install succeeded for `realtek-rtl88xxau/5.2.20.2~20190429`
  on `6.18.50+rpt-rpi-2712`, aarch64; status is installed.
- Module path: `/lib/modules/6.18.50+rpt-rpi-2712/updates/dkms/88XXau_wfb.ko.xz`.
- Vermagic matches `6.18.50+rpt-rpi-2712`, aarch64.
- Kernel inventory contains only `6.18.50+rpt-rpi-2712` and
  `6.18.50+rpt-rpi-v8` module directories. The .50 rpi-2712 image package is
  installed; no newer rpi-2712 kernel was shown in this check.
- RX persistence files were written successfully: blacklist only
  `rtw88_8812au`, load `88XXau_wfb`, and exclude MAC `00:c0:ca:bc:aa:45` from
  NetworkManager using the same file names as TX.
- `update-initramfs` generated `/boot/initrd.img-6.18.50+rpt-rpi-2712` and
  copied it to `/boot/firmware/initramfs_2712`. Driver autoload and the
  per-adapter NetworkManager exclusion were then verified after reboot.
- GStreamer checks passed for `udpsrc`, `rtpjitterbuffer`, `rtph264depay`,
  `h264parse`, `avdec_h264`, `videoconvert`, `autovideosink`, and `videotestsrc`.
- The user confirmed both the HDMI moving-ball test and live-camera H.264
  decoding/display over management SSH. RTP delivery over WFB remains unverified.
- WFB-ng installation is now confirmed; `wfb-server --version` reports
  `26.11.16.42392`, matching TX.
- All six WFB/cluster/RTSP units are confirmed masked, as on TX.
- RX `/etc/gs.key` is installed, mode 600, root:root, 64 bytes, from the single
  pair generated on TX. The video-only profile was written and parsed. During
  the temporary test, RX `wlan1` was observed up, in monitor mode on channel 36.
- The correct wireless command is `iw dev wlan1 info`, not `ip dev wlan1 info`.

## Persistent video-only configuration (vendor units masked)

The configuration-writing commands completed on both nodes:
`/etc/wifibroadcast.cfg` plus `/etc/default/wifibroadcast.drone` on TX and
`/etc/default/wifibroadcast.gs` on RX. Do not rerun the creation script or
regenerate keys; make targeted changes to these existing files.

- One video stream only, stream ID 0; link domain `ninano-pi5-video`.
- Both parsed profiles report 20 MHz, MCS 1, FEC 8/12.
- TX: `udp_direct_tx`, `drone.key`, `listen://0.0.0.0:5602`, parsed KR/149/-1000.
- RX: `udp_direct_rx`, `gs.key`, `connect://127.0.0.1:5600`, parsed KR/149/off.
- Both key files were rechecked as 600, root:root, 64 bytes.
- Channel 149 / 5745 MHz overlaps management Wi-Fi. The temporary test uses
  36 instead, without editing either persistent file.
- Candidate TX `wifi_txpower=-1000` means fixed power INDEX 10 in the inspected
  patched driver, not 10 dBm. RX uses `'off'` for the supervisor's RX-only mode;
  this is not a hardware RF-off command. Do not infer radiated power from `iw`.
- Per-profile environment pins `WFB_NICS` to the currently verified external
  `wlan1` and `WIFIBROADCAST_CFG` to `/etc/wifibroadcast.cfg`.
- Keep service masks. Later startup must account for the template's dependency
  on the parent `wifibroadcast.service`; unmasking only the template is not enough.

### Management channel and regulatory checks

- TX `wlan0`: primary channel 161 / 5805 MHz, width 80 MHz, center 5775 MHz.
- RX `wlan0`: primary channel 157 / 5785 MHz, width 80 MHz, center 5775 MHz.
- Both nominal 80 MHz bands span 5735-5815 MHz (channels 149/153/157/161).
  WFB channel 149 lies inside this band; avoid starting with that candidate.
- Before the RF test, both `iw reg get` outputs showed global US and phy#0
  country 99. The test log confirms TX ran `iw reg set KR`; a subsequent
  regulatory-domain dump has not been reported.
- `init_wlans` calls global `iw reg set KR`, not a per-interface country change.
  This can also affect management Wi-Fi; do not promise that the country change
  is confined to `wlan1`. Do not change the management connection/SSID itself.
- The indoor bench test uses channel 36 / 5180 MHz, HT20. A retrieved
  wireless-regdb KR entry includes 5150-5230 MHz at 23 dBm
  maximum EIRP without DFS, and 5725-5850 MHz at 23 dBm maximum EIRP. This is
  regulatory database information, not proof of actual radiated power or full
  equipment/operational compliance.
- Reference snapshot: `C:/Users/chan/AppData/Local/Temp/wfb-kr-regdb.QVesMV/db.txt`,
  KR section around line 1163, retrieved from the kernel.googlesource.com mirror
  of the upstream wens/wireless-regdb repository (HEAD).

## Indoor RF test: TX adapter disconnects during send

- The temporary `wfb-hdmi-test.service` uses `/run/wfb-hdmi-test.cfg`, pins
  `wlan1` by the role-specific MAC check in the launcher, and does not unmask
  vendor units. TX uses `wifi_txpower = None`; RX retains `'off'`.
- In the 30-second TX test, libx264 reported 30 I frames, 861 P frames and
  3003.26 kb/s at 1280x720. Camera timeout was intentional and independent of
  the radio supervisor's earlier failure. No HDMI video over RF was confirmed.
- On Nov 24 at 11:32:09 and 11:37:03, `wfb_tx` exited 1 with
  `Unable to inject packet: No such device or address`. In the second run
  the supervisor set KR, requested monitor/up and channel 36 HT20, and
  `wfb_tx` reported listening on 5602 for `wlan1` before the failure.
- In `src/tx.cpp`, this diagnostic on the standalone raw-socket path follows
  a failed `sendmsg` on a socket already bound by interface index. It does
  not indicate a remote receiver/key error.
- At both failure times the TX kernel reported `over-current change` on
  several logical ports and `usb 2-1: USB disconnect`. Device `0bda:8812`
  re-enumerated at high speed on `1-1`, then at SuperSpeed on `2-1`.
  The subsequent snapshot showed bus 002, device 006, `wlan1` down with the
  original TX MAC and ifindex 8 (previously 6). Reappearance does not restore
  a socket bound to the old interface.
- The immediate TX failure is now explained by USB disconnection. The logs do
  not isolate a faulty cable, adapter, host port, or insufficient power supply.
  Do not infer that every listed port is faulty or that the Pi had undervoltage.

## Important reboot lesson

TX was initially running .50 when the module was built. Reboot then selected
.60, but DKMS only had a module for .50. USB remained visible with no driver,
and `modprobe` failed because the .60 module was absent. Building/installing
for the running .60 kernel and loading the module restored the interface.

Always check the running kernel after reboot and build against its matching
headers. Never copy an old-kernel module into a new kernel directory or force
its vermagic. DKMS registration does not prove that every already-installed
kernel has a compatible module ready.

## Safe pause and resume

Finish any apt/dpkg, build, DKMS, or initramfs operation before shutdown.
Run `sudo poweroff` on each Pi and wait for shutdown to finish before removing
power. Saved files and installed packages persist. A manually selected monitor
mode may revert to managed mode after boot; this alone is not an error.

On each Pi, begin the next session with read-only checks:

```sh
hostname
uname -r -m
ip -br link
lsusb -d 0bda:8812
ethtool -i wlan1
iw dev wlan1 info
```

If the interface name changes, identify the external adapter by its MAC before
using any interface-changing command. On TX also check `sudo dkms status`, WFB
command availability, and service masks. Missing `wlan1` is not caused merely
by NetworkManager marking it unmanaged.

Next tasks:

1. Stop repeating TX on the unchanged USB path. Power down g22 and inspect
   the cable, connectors and adapter for damage or abnormal heat. Leave g23,
   the matched keys and software configuration alone.
2. If undamaged, isolate the TX USB power path, preferably using an adequately
   rated self-powered USB 3 hub that does not backfeed the Pi. Change one
   variable at a time. Do not bypass USB current protection.
3. After the hardware change, start the existing RX script, then the TX script
   once. Check for HDMI video and new USB over-current/disconnect events
   during the run. Stop and isolate hardware if the fault repeats.
4. Validate camera timing with a separate file/PTS recording before interpreting
   the raw H.264 frame-rate metadata or tuning measured latency.
5. Before a reboot, verify modules for the kernel that will boot; then verify
   driver autoload and the final service configuration.
