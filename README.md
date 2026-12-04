# Redmi K70 / POCO F6 Pro — Linux status

Device: **Xiaomi vermeer**, Qualcomm **SM8550**, Adreno 740.

Current test system: Gentoo ARM64/glibc, systemd, Plasma Wayland; kernel
`7.2.0-vermeer-stable`, based on `4844081af` of
[vermeer-mainline](https://github.com/zuwwik/vermeer-mainline/tree/vermeer-7.2-stable).
Updated: 2026-12-04.

**Works** means the described function was observed on this device. It does not
promise Android feature parity or stability under every workload. User reports
and fresh tests are distinguished below. **Partial**, **Not tested**,
**Not working** and **Disabled** describe the remaining cases.

| Component | Status | Evidence / limitation |
|---|---|---|
| Display | Works | Plasma Wayland, native panel mode, brightness controls |
| Touchscreen | Works | Interactive desktop use; long automated stress test not performed |
| Buttons | Works | Power/display-off and volume; U-Boot menu navigation |
| Wi-Fi | Works | AP discovery, association and IP traffic after enabling WPA TKIP support |
| Bluetooth | Works | Pair/connect and headset profiles |
| Bluetooth headset microphone | Works | HFP/mSBC during capture, real nonzero input, return to A2DP/AAC when idle; EasyEffects path also tested |
| Speakers | Works | User confirmed audible media playback; UCM and topology installed |
| Internal microphone | Works | User confirmed capture; current route duplicates one microphone into stereo |
| Vibration | Works | Force-feedback motor and Plasma Keyboard key feedback confirmed by user |
| Fingerprint | Works | Enrollment, positive/negative verification and lockscreen unlock. Idle request survived 130 seconds with HBM off; actual unlock after deep sleep verified. KDE/PAM and fprintd suspend/release fixes are required |
| Cameras | Works | Three cameras captured real frames natively and through the Android camera API, including after suspend. MM0 keepalive fix prevents the reproduced CAMSS/RPMh stall. Patched Plasma Camera installed; software ISP quality remains below stock Android |
| GPU / Vulkan | Works | Adreno 740, Mesa Turnip 26.2.7, Vulkan 1.4 device; GPU firmware is available in initramfs and loaded at boot |
| Iris VAAPI decode | Works | Actual 4K H.264 hardware decoding; other advertised codec profiles need separate stream tests |
| Iris VAAPI encode | Works | H.264 hardware encode and decode of the resulting stream |
| Accelerometer / rotation | Works | Sensor events and user-confirmed auto-rotation; automatic SSC/proxy startup verified after reboot |
| Ambient light / automatic brightness | Partial | Rear ALS reports lux and is the chosen sensor. Actual ClaimLight/ReleaseLight and DSP measurement-disable verified; KDE brightness curve fix undergoing validation. Front TCS3720 is not enabled |
| Compass / proximity / gyroscope | Works | Fresh Android SensorManager events from all five physical sensors, finite values and increasing timestamps; native SSC remains available |
| UFS / Btrfs | Works | Normal boot/read/write; read-only scrub of root found no errors, device counters zero |
| USB device / serial | Works | Live USB console access |
| USB host in Linux | Works | User reports working OTG; not repeated in the current post-boot checks |
| USB host in U-Boot | Not working | Disabled after earlier controller aborts; USB flash boot not claimed |
| U-Boot menu / Linux boot | Works | Previously tested menu and Linux boot; Android chainloading not supported by this stable setup |
| Battery monitoring | Works | Capacity, voltage, current and temperature readable; accuracy not calibrated |
| Charging | Works | USB charging detected; maximum charging power and long-duration behavior not validated |
| CPU / GPU power profiles | Works | Saver uses schedutil with big-cluster ceilings 1.786/1.843 GHz; little cluster unchanged. Balanced restores full CPU ranges and dynamic GPU. Performance selects CPU/GPU performance governors at stock limits. Readback and resume tested; battery-life gain not measured |
| VPN | Works | WireGuard encrypted IPv4 and IPv6 traffic passed between isolated network namespaces; TUN and XFRM interfaces created. OpenVPN and its NetworkManager plugin installed; external provider configuration not tested |
| Thermal management | Partial | Kernel thermal controls remain enabled; temperature readable, full thermal validation not performed |
| Suspend / resume | Works | Repeated short Gentoo deep-suspend cycles without device failures; fingerprint unlock after wake tested. Long standalone sleep and overnight drain are not measured |
| Reboot / shutdown | Partial | Linux reboot observed; prolonged shutdown and no-USB behavior need repeated testing |
| Cellular modem / GNSS | Works (reported) | User-maintained status; not revalidated here. This test handset has damaged EFS/NV and uses a private modem-disabled DTB; public kernel defaults keep it enabled |
| Waydroid on this Gentoo image | Works | Android 13 ARM64-only boots; app-UID HTTPS, three camera streams and five physical sensors tested. Iris H.264 4K decode and H.264 encode passed concurrently with Linux VA-API. Other Android codec profiles retain software implementations; Android cgroup-v1 policy is not fully reproduced on this cgroup-v2 host |
| NFC / infrared | Not tested | No fresh functional test |

The current stable kernel and newly generated generic initramfs rebooted
successfully; VA-API, live camera frames and sensor availability were checked
after that boot.

Known boot warnings remain for a PMIC probe and audio device-link ordering.
Known log limitations: a single GMU fenced-register delay was observed without
a GPU reset or hang during the media checks. Android still reports cgroup-v1
policy limitations on the cgroup-v2 host. The new Waydroid/Obsidian release
passed offline filesystem/data checks, sparse-image checks and comparison of
extracted files with the build tree. Full-image boot validation is pending;
the current kernel and generic initramfs have booted successfully. Short tests
do not establish overnight stability.

## Sources

- [Rootfs builder and integration](https://github.com/zuwwik/vermeer-userspace/tree/rootfs-kit)
- [Kernel](https://github.com/zuwwik/vermeer-mainline/tree/vermeer-7.2-stable)
- [U-Boot](https://github.com/zuwwik/vermeer-u-boot)
- [Cameras](https://github.com/zuwwik/vermeer-camera)
- [Plasma Camera](https://github.com/zuwwik/vermeer-plasma-camera)
- [Audio and Bluetooth policy](https://github.com/zuwwik/vermeer-audio)
- [Fingerprint](https://github.com/zuwwik/vermeer-fingerprint)

Firmware, trusted applications, calibration, credentials and fingerprint templates
are not published here. Device-specific problems should include kernel/userspace
versions and relevant redacted logs; private identifiers are unnecessary.
