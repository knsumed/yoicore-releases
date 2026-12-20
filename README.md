<p align="center"><img src="yoi-logo.png" alt="yoiCore logo" width="160"></p>

# yoiCore-linux releases

Live ISOs and binary packages of **yoiCore-linux**, an LFS-based distribution
with OpenRC, an LLVM/Clang toolchain and the advina desktop. Its package
manager, `yoi`, runs on Portage.

Download page: <https://yoicore.pages.dev>

## What is here

| Release | Contents |
|---|---|
| `iso-<date>` (latest) | `yoicore-<date>-x86_64.iso`, `SHA256SUMS` (and `SHA256SUMS.asc` once builds are signed) |
| `packages` | The binhost: binary packages plus the `Packages` index. The installer downloads the advina desktop from it, and installed systems use it for updates. |

The build pipeline publishes every release automatically. A release is
published only once its ISO has booted in BIOS and UEFI.

## Check a download

```
sha256sum --check SHA256SUMS
```

Test builds are not signed yet: they boot, but their installer refuses to
install an unsigned system.

yoiCore-linux is a personal prototype. Its own code is GPL-2.0, and each
package keeps its own licence.
