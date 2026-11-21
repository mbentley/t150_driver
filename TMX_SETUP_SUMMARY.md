# TMX Wheel Setup Summary

## What Was Done

### 1. Modified hid-t150 Driver
**Location:** `/home/mbentley/git/scarburato/t150_driver/`

**Changes made:**
- **hid-t150/hid-t150.h**: Added TMX device ID definitions
  - `USB_TMX_PRODUCT_ID = 0xb67e` (your TMX wheel)
  - `USB_T300RS_PRODUCT_ID = 0xb67f` (T300 RS support)

- **hid-t150/hid-t150.c**: Added TMX and T300 RS to device table
  - Line 160: Added TMX entry
  - Line 161: Added T300 RS entry

**Status:** ✅ Installed via DKMS (version 1.0)

### 2. Installed TMX-Driver (Initialization Module)
**Location:** `/home/mbentley/git/emtek995/TMX-driver/`

**Purpose:** Initializes TMX wheel from GIP mode (b67e) to FFB mode (b67f)

**Status:** ✅ Installed via DKMS (version 0.1)

## How It Works

1. TMX wheel plugs in as `044f:b67e` (GIP mode - Xbox controller emulation)
2. **Problem:** xpad driver claims it before tmx_driver can initialize it
3. **Solution:** Run init script that temporarily unloads xpad, allows tmx_driver to work, then reloads xpad

## How to Use Your TMX Wheel

**Every time you plug in the wheel, run:**
```bash
sudo /home/mbentley/git/emtek995/TMX-driver/init-tmx.sh
```

This script will:
- Unload xpad temporarily
- Prompt you to unplug/replug the wheel
- tmx_driver initializes it (b67e → b65d → b67f)
- hid-t150 provides force feedback support
- Reload xpad for other controllers

## Installed DKMS Modules

```bash
# Check installed modules
dkms status

# Expected output:
# t150/1.0: installed
# tmx_driver/0.1: installed
```

## Loaded Kernel Modules

```bash
lsmod | grep -E "hid_t150|tmx_driver"

# Expected output:
# hid_t150               28672  0
# tmx_driver             12288  0
```

## What's NOT Needed

❌ Udev rules (removed - they don't work with xpad wildcard matching)
❌ Manual unbind commands (handled by init script)
❌ Python tmdrv (using kernel module instead)

## Files Modified/Created

**Modified (source code):**
- `/home/mbentley/git/scarburato/t150_driver/hid-t150/hid-t150.h`
- `/home/mbentley/git/scarburato/t150_driver/hid-t150/hid-t150.c`

**Created (helper script):**
- `/home/mbentley/git/emtek995/TMX-driver/init-tmx.sh`

**Installed (system):**
- `/usr/src/t150-1.0/` (DKMS source)
- `/usr/src/tmx_driver-0.1/` (DKMS source)
- Kernel modules in `/lib/modules/$(uname -r)/`

## Verification

After running the init script and plugging in the wheel, verify with:

```bash
dmesg | tail -30
```

You should see:
- `probing for wheel` (tmx_driver)
- Product changes: `b67e` → `b65d` → `b67f`
- `hid-t150 0003:044F:B67F.xxxx: Setup completed! Firmware version is 20`
- `input: Thrustmaster Thrustmaster TMX Racing Wheel`
