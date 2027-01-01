# android_vendor_samsung_dreamlte

Vendor repository for the Samsung Galaxy S8 (`dreamlte`).

**This repository does not contain proprietary blobs.** Samsung firmware, camera libraries, Dolby audio effects, Bluetooth firmware, and related binaries remain under their original proprietary licenses. No redistribution right for those files is claimed here.

## What is included

- `proprietary-files.txt`: list of dreamlte-specific blobs required by the device tree
- `extract-files.sh` / `setup-makefiles.sh`: extraction and makefile generation helpers
- stub `Android.mk`, `BoardConfigVendor.mk`, and `dreamlte-vendor.mk`

After a local extraction, `setup-makefiles.sh` regenerates the vendor makefiles and the `proprietary/` directory. That directory is gitignored.

## Upstream sources

The blob list and helper scripts come from:

- [codeberg.org/universal8895/android_device_samsung_dreamlte](https://codeberg.org/universal8895/android_device_samsung_dreamlte), `lineage-23.2`
- local blob inventory originally taken from [codeberg.org/universal8895/proprietary_vendor_samsung](https://codeberg.org/universal8895/proprietary_vendor_samsung), `lineage-23.0`

The generated vendor makefiles in a private build tree may reference files such as camera HALs, IMX333/IMX320 firmware, BCM4361 Bluetooth firmware, NFC firmware, and `libswdap.so`. Those files are **not** published in this GitHub repository.

## How to populate the vendor tree

Place this repository at `vendor/samsung/dreamlte` inside an Evolution X checkout, then extract from a lawful source you already possess, for example a personal device dump:

```bash
cd device/samsung/dreamlte
./extract-files.sh /path/to/dump
```

or, if you keep the helper scripts in this vendor repository:

```bash
./extract-files.sh /path/to/dump
./setup-makefiles.sh
```

The extract scripts expect LineageOS/Evolution X `tools/extract-utils`.

Do **not** use the leftover Galaxy S21 vendor partition that may be present on a reused handset. That partition is not a dreamlte blob source.

## License and redistribution

- Helper scripts keep the original CyanogenMod / LineageOS Apache-2.0 headers.
- Blob filenames in `proprietary-files.txt` are an inventory, not a grant of license.
- Dolby (`libswdap.so`) is a proprietary audio effect and is listed only so a local extraction can find it.
- Anyone building this device must obtain the blobs themselves.

## Current status

The public vendor layout is ready for extraction. A complete hardware image cannot be produced from this repository alone. No blob in this project has been functionally tested on Evolution X 12.5.
