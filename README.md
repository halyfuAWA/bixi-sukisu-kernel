# bixi-sukisu-kernel

Xiaomi MIX Flip 2 (`bixi`) HyperOS 4.0.5.0.XOHCN (`6.6.118-android15-8-g0908354dac1b-ab16143355-4k`) GKI 2.0 kernel build:

- **SukiSU Nova Built-in** (`builtin` branch pinned at `4bec532dd447e2852aa8932afa768255350c103a`)
- **SUSFS** (`gki-android15-6.6` pinned at `5391c3b97e52e2b3554893cec6ee57f9f921dd61`)
- **KPM** (`CONFIG_KPM=y` + `SukiSU_KernelPatch_patch v0.14.0` `patch_linux`)
- **Native Container Switches** (Docker / Droidspaces / OpenWrt container: `SYSVIPC` via KABI 6/7/8, `POSIX_MQUEUE`, `IPC_NS`, `PID_NS`, `USER_NS`, `DEVTMPFS`, `MACVLAN`, `IP6_NF_NAT`, `IP6_NF_TARGET_MASQUERADE`, `NETFILTER_XT_MATCH_ADDRTYPE`)
- **Exact KMI & Stock GKI Module Cert Gate**: embeds real `boot_b.img` GKI module signing key (`DA:85:6B:3D:...`), verifies `module_layout=0x4e276f37` and real OS4.0.5.0 vendor `.ko` CRCs (`boot_stats`, `cfg80211`, `goodix_core`, `qca_cld3_peach_v2`, `rmnet_core`).
- Outputs both AVB-matched `boot.img` (100,663,296 bytes) and `AnyKernel3` zip.
