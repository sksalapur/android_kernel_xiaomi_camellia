# Linux Kernel 4.14.357-openela for Xiaomi `camellia` (VoltageOS 17)

Kernel source for Redmi Note 10 5G / Redmi Note 10T 5G / POCO M3 Pro 5G (`camellia`, MediaTek MT6833), forked from [cristidclxvi/android_kernel_xiaomi_camellia](https://github.com/cristidclxvi/android_kernel_xiaomi_camellia) (`lineage-24.0`, `4.14.357-openela` + MiCode `camellian-t-oss`).

## Upstream LineageOS 24.0 Base (`cristidclxvi`)

- Merged MiCode `camellian-t-oss` (`4.14.186`) up to OpenELA `4.14.357`.
- Backported Linux 5.10 BPF subsystem + upstream fixes (up to `5.10.276`) & arm64 Spectre-BHB mitigations so Android 16/17 `bpfloader` and `netd` pass cleanly alongside `ro.bpf.kver_override=5.10.239`.
- Full `LLVM=1 LLVM_IAS=1` (`clang r383902`) kbuild/BoringSSL fixes without GNU binutils.
- Camera sensor table fix (`-DTARGET_PRODUCT_CAMELLIA`), LineageOS charging control (`/sys/class/power_supply/battery/charge_enabled`), and HBM support.

## VoltageOS 17 (`sksalapur`) Additions (`voltage-17`)

- `c90b0c69b7ef` — `arm64: configs: camellian_gl: enable CONFIG_KALLSYMS_ALL for APatch`
- `d20530c61236` — `arm64: configs: camellian_gl: fix APatch/KernelPatch compatibility on 4.14`
- `0575c93a64ff` — `arm64: configs: camellian_gl: unset CONFIG_CROSS_COMPILE for LLVM=1 incremental builds`
- `c88153013f53` — `input: touchscreen: camellia: enable touch support in recovery` (Novatek `NT36672C` & FocalTech `FT8722` DRM/recovery firmware load path)

## Credits

- **Linux Kernel, OpenELA (`4.14.357`), MediaTek & Xiaomi MiCode (`camellian-t-oss`)** — Base kernel and SoC/device drivers.
- **[cristidclxvi](https://github.com/cristidclxvi)** — `lineage-24.0` rebase, OpenELA 4.14.357 merge, Linux 5.10 BPF backport, LLVM/IAS fixes, and camera/display/charging fixes.
- **[LineageOS](https://github.com/LineageOS)** (`sm6150` / `sm8150` / `mt6785` kernel trees) — Linux 5.10 BPF backport series & Clang kbuild/BoringSSL fixes.
- **[dm700-devs](https://github.com/dm700-devs)** — Early `camellia` kernel bring-up (`rio004`, `bengris32`, `SahilSonar`, et al.).
- **[Clément Songis](https://github.com/clement-songis)** — `charge_enabled` bypass node & power supply work.
- **[sksalapur](https://github.com/sksalapur)** — APatch/`KALLSYMS_ALL` kernel support, LLVM incremental config fix, and touchscreen support in recovery.
