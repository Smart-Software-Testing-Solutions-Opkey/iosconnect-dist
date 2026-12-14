# iosconnect

Use iOS devices from your team's device cloud on your own Mac. A reserved device is
available to the standard `idevice*` command-line tools — and, for iOS 16 and earlier,
in **Xcode** — as if it were plugged into your USB port.

Single universal build — runs natively on **Apple Silicon (M1/M2/M3)** and **Intel** Macs.
**Signed and notarized by Apple**, so it installs with no Gatekeeper warnings.

> This repository hosts the ready-to-use binaries only. (The source code is maintained
> separately.)

---

## Install

No login required — download the latest signed build and install it:

```bash
curl -L -o iosconnect \
  https://github.com/Smart-Software-Testing-Solutions-Opkey/iosconnect-dist/releases/latest/download/iosconnect
chmod +x iosconnect
sudo mv iosconnect /usr/local/bin/
iosconnect -h
```

Prefer a disk image? Download **`iosconnect.dmg`** from the
[latest release](https://github.com/Smart-Software-Testing-Solutions-Opkey/iosconnect-dist/releases/latest),
open it, and drag `iosconnect` into `/usr/local/bin`.

### Verify your download (optional)

```bash
shasum -a 256 iosconnect
# expect: a379fa9f3447b4169c6f4bb2ff109a8146196fbde04611f43301490f6afba20f
```

> If you download via a web browser and macOS blocks it, clear the download flag once:
> ```bash
> xattr -dr com.apple.quarantine /usr/local/bin/iosconnect
> ```

---

## First-time setup (once per Mac)

Store your credentials — they are encrypted and kept only on this Mac:

```bash
iosconnect config -email you@company.com
```

You will be asked for your **access key**. It is not shown on screen and not kept in your
shell history. Use the access key from your device-cloud account.

---

## Everyday use

**1. See what's available**

```bash
iosconnect list
```

**2. Reserve a device** (by name or id — it asks how long you want it)

```bash
iosconnect reserve <device>
```

**3. Make your reserved devices visible to your tools**
Keep this running while you work; press `Ctrl-C` to stop.

```bash
sudo iosconnect up
```

Your reserved devices are now available to the command-line tools (`idevice_id -l`,
`ideviceinstaller`, …). For **iOS 16 and earlier** the device also shows in **Xcode** —
restart Xcode once after the first `up` so it picks the device up. (iOS 17+ devices work
with the command-line tools; they don't appear in Xcode's Devices window yet.)

**4. Give the device back when you're done**

```bash
iosconnect release <device>
```

---

## Other commands

| Command | What it does |
|---|---|
| `iosconnect status` | Show your setup and what you currently hold |
| `iosconnect logout` | Remove your stored credentials from this Mac |
| `iosconnect -h` | Full command list |

Run `iosconnect <command> -h` to see a command's own options.

---

## Requirements

- macOS (Apple Silicon or Intel)
- Admin rights for `sudo iosconnect up` (it needs to make devices visible to your tools)

## Troubleshooting

| Problem | Fix |
|---|---|
| Device doesn't appear in Xcode | Make sure `sudo iosconnect up` is running, then restart Xcode. iOS 17+ devices don't appear in Xcode yet — use the `idevice*` command-line tools for those |
| `iosconnect: command not found` | Re-run the install steps; make sure `/usr/local/bin` is on your `PATH` |
| `Malformed Mach-o file` | The download was incomplete — re-run the `curl` command and check the SHA-256 above |
| macOS blocked a browser download | `xattr -dr com.apple.quarantine /usr/local/bin/iosconnect` |
| Credentials rejected | Re-run `iosconnect config -email you@company.com` and enter a current access key |
