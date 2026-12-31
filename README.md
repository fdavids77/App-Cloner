# APK Clone Factory

Universal APK clone builder — creates multiple uniquely-packaged copies of any Android app so they can be installed side-by-side on the same device. Built for rooted Pixel devices with Private Space support.

Tested with **WhatsApp**, **WhatsApp Business**, and **Tinder**. Works with any split APK (XAPK/APKM) or pre-merged APK.

## Quick Start

```bash
# 1. Set up tools (one-time)
./prepare.sh

# 2. Build clones
./clone-factory.sh --app whatsapp --input WhatsApp.xapk --count 7
```

Signed APKs land in `output/<app>/`.

## Requirements

- **Linux** (tested on WSL2 Kali and native Debian/Ubuntu)
- **Java JDK** (`default-jdk`)
- **apktool** (downloaded by `prepare.sh` if missing)
- **zipalign** and **apksigner** (from `android-sdk-build-tools` or standalone)
- **aapt** (for package/version detection)
- **python3** (for app-specific smali patches)
- **adb** (only needed with `--install` / `--private-space`)

Run `./prepare.sh` to install everything automatically, including APKEditor.jar for split APK merging.

## Usage

```
./clone-factory.sh --app <name> --input <file> --count <n> [options]
```

### Required Flags

| Flag | Description |
|------|-------------|
| `--app <name>` | Label for this build (used in output filenames and directory names, e.g. `whatsapp`, `tinder`) |
| `--input <file>` | Path to source `.xapk`, `.apkm`, or `.apk` file |

### Optional Flags

| Flag | Description |
|------|-------------|
| `--count <n>` | Number of clones to build (default: 6) |
| `--start <n>` | Start clone numbering at N (default: 1). Use this to extend an existing set without rebuilding |
| `--install` | ADB-install each clone after building |
| `--private-space <uid>` | Install to Private Space user (typically `10`, requires root) |
| `--dry-run` | Print what would be built without actually building |
| `--rewrite-string-literals` | Rewrite hardcoded package-name strings in smali (see WhatsApp notes below) |
| `--keystore <path>` | Custom signing keystore (default: `my.keystore` in script dir) |
| `--key-alias <alias>` | Keystore alias (default: `wakey`) |
| `--key-pass <pass>` | Keystore password (default: `yourpassword`) |

### Examples

```bash
# Build 7 WhatsApp clones (clone1–clone7)
./clone-factory.sh --app whatsapp --input WhatsApp.xapk --count 7

# Build clones 8, 9, 10 using an existing merged APK
./clone-factory.sh --app whatsapp --input WhatsApp_merged.apk --start 8 --count 3

# WhatsApp with the const-string rewrite (required for WA 2.26.20.72+)
./clone-factory.sh --app whatsapp --input WhatsApp.xapk --count 3 --rewrite-string-literals

# WhatsApp Business
./clone-factory.sh --app whatsapp_business --input WhatsAppBusiness.xapk --count 4

# Tinder — build and install to main profile
./clone-factory.sh --app tinder --input tinder.xapk --count 3 --install

# Tinder — build and install to Private Space (user 10)
./clone-factory.sh --app tinder --input tinder.xapk --count 3 --install --private-space 10

# Dry run — validate without building
./clone-factory.sh --app whatsapp --input WhatsApp.xapk --count 7 --dry-run
```

## How It Works

1. **Extract** — unzips XAPK/APKM to get the split APKs (skipped for `.apk` input)
2. **Merge** — combines splits into a single APK via [APKEditor](https://github.com/REAndroid/APKEditor)
3. **Decompile** — `apktool d` on the merged APK (fresh decompile per clone to avoid cross-contamination)
4. **Patch AndroidManifest.xml:**
   - Renames `package` to `com.original.cloneN`
   - Renames all `android:authorities` to match
   - Deletes `<permission>` declarations (prevents `INSTALL_FAILED_DUPLICATE_PERMISSION`)
   - Sets `android:extractNativeLibs="true"`
   - Removes `requiredSplitTypes` / `splitTypes` attributes
   - Strips Samsung multiwindow declarations
   - Strips unknown hex `foregroundServiceType` values (apktool 3.x compat)
5. **Patch apktool.yml** — updates `packageId` to the new package name
6. **Widen DUMMYVAL attrs** — fixes apktool 3.x `aapt2 link` failures on guessed attribute formats
7. **Apply app-specific patches** — runs `patches/<app>.py` if present (e.g. WhatsApp SecurePendingIntent fix)
8. **Rewrite string literals** (opt-in) — targeted `const-string` rename for hardcoded `setPackage()` calls
9. **Rebuild** — `apktool b` produces an unsigned APK
10. **Fix native libs** — removes compressed `.so` files and re-adds them uncompressed via `zip -0` (all ABIs)
11. **Align + sign** — `zipalign` then `apksigner` with the project keystore
12. **Install** (optional) — ADB push to main profile or Private Space

## App-Specific Patches

Patch scripts live in `patches/` and run automatically when their filename matches the `--app` name.

| File | App | What it does |
|------|-----|-------------|
| `whatsapp.py` | WhatsApp | Neutralises `SecurePendingIntent` throw blocks in smali |
| `whatsapp_business.py` | WhatsApp Business | Symlink to `whatsapp.py` (same patches) |
| `rewrite_string_literals.py` | Any (opt-in) | Rewrites bare `"com.whatsapp"` const-strings passed to `setPackage`, `setClassName`, `ComponentName.<init>`, etc. Required for WA 2.26.20.72+ where the EULA flow hardcodes `setPackage("com.whatsapp")` |

To add patches for a new app, create `patches/<app-name>.py` that accepts three args: `<decompiled_dir> <original_pkg> <new_pkg>`.

## Private Space Install (Rooted Pixel)

Private Space runs as a separate Android user (typically user 10). To install clones there:

```bash
# Via the script
./clone-factory.sh --app whatsapp --input WhatsApp.xapk --count 3 --install --private-space 10

# Manual single APK
adb push output/whatsapp/whatsapp_clone1_signed.apk /data/local/tmp/c.apk
adb shell su -c 'pm install --user 10 /data/local/tmp/c.apk'
```

Find your Private Space user ID:
```bash
adb shell pm list users
# Look for "Private space" — usually UserInfo{10:Private space:...}
```

## Troubleshooting

### `INSTALL_FAILED_NO_MATCHING_ABIS`

The APK's native libraries don't match the device CPU. Usually caused by downloading the wrong XAPK variant — grabbing 32-bit (`armeabi-v7a`) for a 64-bit-only device (Pixel 7+ dropped 32-bit).

```bash
# Check what ABIs are in the built APK
unzip -l output/tinder/tinder_clone1_signed.apk | awk '/lib\// {print $4}' | cut -d/ -f1-2 | sort -u

# Check what the device supports
adb shell getprop ro.product.cpu.abilist
```

**Fix:** re-download the **arm64-v8a** or **universal** variant from APKMirror/APKPure, delete `work/<app>/` and `output/<app>/`, and rebuild.

### `INSTALL_FAILED_DUPLICATE_PERMISSION`

A previous clone left a custom permission on the device. The script already strips `<permission>` declarations, but if you hit this on an older build:

```bash
# Find and uninstall the conflicting clone
adb shell pm list packages | grep clone
adb uninstall <conflicting.package>
# Or for Private Space:
adb shell su -c "pm uninstall --user 10 <conflicting.package>"
```

### `Error: Invalid or corrupt jarfile APKEditor.jar`

The download was interrupted. As of v2.2, `prepare.sh` validates the JAR and re-downloads automatically:

```bash
rm -f APKEditor.jar
./prepare.sh
```

### Clone installs but crashes on launch

Common causes:
1. **Root detection** — add the clone package to Magisk DenyList
2. **SecurePendingIntent** (WhatsApp) — should auto-patch. Check with: `grep -r "SecurePendingIntent" work/<app>/clone1/smali*/`
3. **Hardcoded package strings** (WhatsApp 2.26.20.72+) — rebuild with `--rewrite-string-literals`
4. **Firebase crash** — clones can't receive push notifications (expected; usually non-fatal)
5. **Certificate pinning** — affects network calls only, not launch

### Google Sign-In doesn't work (Tinder)

Expected. OAuth client IDs are bound to `com.tinder` + Tinder's release signing certificate. Clones have a different package name and signing key. Use phone/email login instead.

## Output Structure

```
App-Cloner/
├── clone-factory.sh          # main script
├── prepare.sh                # one-time setup
├── versions.json             # build history (auto-updated)
├── patches/
│   ├── whatsapp.py           # WhatsApp smali patches
│   ├── whatsapp_business.py  # symlink → whatsapp.py
│   └── rewrite_string_literals.py
├── work/                     # intermediate build files (gitignored)
│   └── <app>/
│       ├── bundle/           # extracted XAPK splits
│       ├── merged.apk        # merged single APK
│       └── clone<N>/         # decompiled + patched per clone
└── output/                   # final signed APKs (gitignored)
    └── <app>/
        └── <app>_clone<N>_signed.apk
```

## Version History

| Version | Changes |
|---------|---------|
| v2.4 | Restored `--start` flag for clone range (was present in v1.5, lost in v2.x rewrite) |
| v2.3 | `--rewrite-string-literals`: targeted const-string rewrite for WA 2.26.20.72+ EULA SecurityException |
| v2.2 | Hardening: `set -o pipefail`, APKEditor.jar integrity check, post-merge output guard, multi-ABI `.so` re-injection, DUMMYVAL format widening, foregroundServiceType hex stripping |
| v1.5 | WhatsApp Business support, `--start`/`--count` range, generic SecurePendingIntent patching |
| v1.3 | Switch to apktool for decompile/rebuild (APKEditor for merge only) |
| v1.2 | Samsung multiwindow cleanup, duplicate permission removal |
| v1.1 | Uncompressed `.so` injection with `zip -0` |
| v1.0 | Basic clone: manifest patch + rebuild |

## Related Projects

- [whatsapp-clone-builder](https://github.com/fdavids77/whatsapp-clone-builder) — WhatsApp-specific clone builder (predecessor)
- [PrivateSpaceMod](https://github.com/fdavids77/PrivateSpaceMod) — Magisk+LSPosed module for Private Space unlock and hiding
- [PSLabelHider](https://github.com/fdavids77/PSLabelHider) — LSPosed module to hide Private Space UI elements

## License

MIT
