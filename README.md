# Native Android Auto ON an AI Box — The Full Tutorial
### Real Android Auto running on the box itself (Ottocast P3 Pro), by KN Purple Workshop

*Written 26 December 2026 from two complete, proven builds (22 Dec 2026, and a from-scratch rebuild after a full factory wipe on 26 Dec 2026). Discussion thread on XDA: https://xdaforums.com/t/guide-native-android-auto-running-on-an-ai-box-ottocast-p3-pro-no-phone-in-the-session.4814970/*

---

## What you're building

Every AI box (Ottocast, Carlinkit TBox, etc.) can *receive* Android Auto from a phone, or *pretend to be a phone* to the car. This tutorial does something different: it installs the real Android Auto app (gearhead) **on the box itself**, makes the box's own Android grant it the one permission Google reserves for car manufacturers, and runs a full AA session from the box — received by a head-unit app on the same box and shown on the car screen. No phone takes part in the AA session. (Your phone can still lend the box a data hotspot.)

Result, proven in a Toyota Yaris: full modern AA — split-screen widgets, satellite Maps with live GPS from the box, media widgets, Gemini assistant — all sourced from a matchbox-sized AI box.

![Android Auto running on the box, on the TV](20261226_122857.jpg)
![Android Auto live in the Yaris — satellite Maps, GPS locked](20261226_133012.jpg)

## Why it's hard (the 30-second version)

AA's head-unit server will not serve a session unless AA holds the Android role `SYSTEM_AUTOMOTIVE_PROJECTION`. Google's own documentation says that role is for system apps and **"only OEMs can grant this role."** On a normal device the role's holder is decided by a framework config value, `config_systemAutomotiveProjection` — which is empty on these boxes. So AA installs, its settings open, its server even listens… and every receiver connection dies silently. The fix is a Magisk module that supplies that config value systemlessly, plus a privileged-app stub so AA *qualifies* for the role. Everything else in this tutorial exists to support that one move.

## ⚠️ Read this first — scope and risks

- **Proven only on the Ottocast P3 Pro** (model PCS61, Android 13, Qualcomm SM6225), rooted with Magisk v31.1. The method should transfer to similar rooted boxes, but nobody has tested that. Do not promise it, do not assume it.
- **Root is required**, with everything that implies. If your box is not already rooted, stop here — rooting it is a different tutorial and a different risk.
- **Back up before you start.** If you have an EDL backup of your box (we do — a verified "SAFE" folder), this whole tutorial is low-drama. If you don't, understand that a bad module can mean a bad day. Every step below is reversible, and the undo is written down at the end.
- **The AA version is not negotiable: 16.9.666314.** Version 17.3 was tried exhaustively and never handshakes with the receivers. 16.9 does. Later versions are untested and will also try to update themselves over your work.
- **Never accept a system firmware update on the box without checking what it does to root and modules first.**

## The kit list

| File | What it is | Notes |
|---|---|---|
| `AndroidAuto-16-arm64.xapk` | Android Auto **16.9.666314**, arm64, Google-signed | Must be exactly this version. Verify the signature before installing anything. |
| `KN-AA-RoleFix-module.zip` | KN Purple Workshop Magisk module | Framework overlay + priv-app stub + privapp-permissions for gearhead 16.9. The heart of the whole thing. **Not attached yet — see "The RoleFix module" below.** |
| `zygisk-detach-v1.24.0.zip` | j-hc's zygisk-detach module (GitHub) | Hides AA from the Play Store so it can never be updated. |
| Termux APK (arm64) | Terminal for the box | Needed to run the detach menu — it needs a real terminal. |
| Open Headunit APK | Headunit Revived, by André Rinas | The receiver. Choose Self Mode. (Headunit Reloaded by Emil Borconi also works — Phone Mode — but its AA search keyboard doesn't open; Open Headunit's does.) |
| KN Send APK (or any ADB shell route) | Shell access to the box | Every command below runs in a root-capable shell on the box. |
| *(Recommended)* `KN-ADB5555-module-v1.zip` | KN Purple Workshop Magisk module | Makes ADB listen on port 5555 permanently, so shell access survives reboots and network changes. |

On the box you also need: **Magisk** with **Zygisk ON** (Settings inside Magisk — zygisk-detach needs it), and a **Google account signed in** on the box.

## The RoleFix module — why there's no download (yet)

The module zip is deliberately **not** attached to this repo yet. The method is proven on exactly one box — my P3 Pro, on the firmware in this tutorial. Before putting a boot-critical Magisk module out for other people's boxes, I want to know what boxes people would actually run it on. If you have an AI box and you'd try this, shout in the [XDA thread](https://xdaforums.com/t/guide-native-android-auto-running-on-an-ai-box-ottocast-p3-pro-no-phone-in-the-session.4814970/) with your **box model and firmware version**. If there's enough interest from P3 Pro owners on the same firmware, the zip will land here as a Release. Everything else in the tutorial — every step, every command, every trap — is written out in full below, either way.

---

## Step 0 — Prep checks

1. Magisk → Settings → **Zygisk: ON**. Reboot if you changed it.
2. Open your shell route to the box (KN Send → your device → ⋮ → Advanced monitor → Shell, or ADB).
3. In Magisk → **Superuser**, make sure **Shell** is ticked ON. (If it isn't, every `su` command below fails with "Permission denied". The tick is live immediately — no reboot.)

## Step 1 — Install Android Auto 16.9 (split install)

The box's package manager can't do a one-shot multi-APK install, so we install the XAPK's splits in a manual session — the exact method used in both proven builds.

1. Send `AndroidAuto-16-arm64.xapk` to the box's Download folder. **Watch the filename:** files that arrive via chat/KN Send can land under a display name with spaces and no extension (ours arrived as `Android Auto 16.9 XAPK`). Quote the name in commands, and rename away any ` (1)` suffix — Android refuses those.
2. Extract it:

```
mkdir -p /sdcard/Download/aa16
cd /sdcard/Download/aa16
unzip -o "../AndroidAuto-16-arm64.xapk"
```

(Use your actual filename.) You should see four APKs that matter — `com.google.android.projection.gearhead.apk` (the base), `config.arm64_v8a.apk`, `config.en.apk`, `config.xxhdpi.apk` — plus other language/density splits you can ignore.

3. Check the four sizes — you'll need them exactly:

```
ls -l
```

For the genuine 16.9.666314 XAPK they are: base **22503288**, arm64 **5046830**, en **1294546**, xxhdpi **2681356** — total **31526020**. If yours differ, you have a different build: stop and check what you've got.

4. Create the install session (use YOUR total if it differs):

```
pm install-create -r -S 31526020
```

It answers with a session number, e.g. `Success: created install session [1470394098]`. Use that number in the next four commands.

5. Write the four splits, one at a time (session number and sizes from your files):

```
pm install-write -S 22503288 1470394098 base /sdcard/Download/aa16/com.google.android.projection.gearhead.apk
pm install-write -S 5046830 1470394098 arm64 /sdcard/Download/aa16/config.arm64_v8a.apk
pm install-write -S 1294546 1470394098 en /sdcard/Download/aa16/config.en.apk
pm install-write -S 2681356 1470394098 xxhdpi /sdcard/Download/aa16/config.xxhdpi.apk
```

Each should answer `Success: streamed N bytes`. (An `avc: denied … permissive=1` line during the base write is noise on this box — it is allowed, and the write still succeeds.)

6. Commit:

```
pm install-commit 1470394098
```

**`Success`** = Android Auto 16.9 is installed.

## Step 2 — Grant AA its permissions

```
pm grant com.google.android.projection.gearhead android.permission.BLUETOOTH_CONNECT
pm grant com.google.android.projection.gearhead android.permission.BLUETOOTH_SCAN
pm grant com.google.android.projection.gearhead android.permission.ACCESS_FINE_LOCATION
```

Silence means granted. (Type each command cleanly on its own line — a pasted line glued to itself fails with "Unknown permission", harmless, just re-run it.)

## Step 3 — Flash the KN AA RoleFix module (on its own)

1. Send `KN-AA-RoleFix-module.zip` to the box.
2. Magisk → **Modules** → **Install from storage** → pick the zip.
3. **Reboot** when it offers.

Flash it **alone** — no other module changes in the same reboot — so if anything ever misbehaves you know exactly what changed. What it does, systemlessly (nothing on the real partitions is touched):

- A framework overlay setting `config_systemAutomotiveProjection = com.google.android.projection.gearhead` (the OpenGApps AndroidAutoOverlay approach).
- A `/product/priv-app/AndroidAutoStub/` holding the Google-signed gearhead 16.9 splits, making AA a privileged system app so it *qualifies* for the role (the architecture Samsung and HiBy use).
- A privapp-permissions allowlist XML for gearhead.

Undo at any time: Magisk → Modules → KN AA Role Fix → Remove → reboot.

## Step 4 — Grant the role

Back in the shell:

```
su -c "cmd role add-role-holder android.app.role.SYSTEM_AUTOMOTIVE_PROJECTION com.google.android.projection.gearhead"
```

**Success is silent** — straight back to a clean prompt. Verify:

```
dumpsys role | grep -i -A3 AUTOMOTIVE
```

The holder should be gearhead. (Note: `cmd role get-role-holders` does not exist on this build — dumpsys is the check. And know that without Step 3's module, the grant command fails with a "Failed" error even as root — we proved that the hard way. The module is not optional.)

## Step 5 — Detach AA from the Play Store (do this BEFORE Play ever updates anything)

This freezes AA at 16.9 forever and removes Google's "you must update" leverage.

1. Send the box the **Termux APK** and install it (any installer), and send across `zygisk-detach-v1.24.0.zip`.
2. Magisk → Modules → Install from storage → the detach zip → **Reboot**.
3. Magisk → Superuser → **Termux: ON**.
4. Open **Termux** on the box, type `su`, Enter.
5. Run the detach tool. **Version quirk (v1.24.0):** the installer *moves* the tool to the module root, so the full path is:

```
/data/adb/modules/zygisk-detach/detach
```

(Plain `detach` at a root prompt fails with "not found" — the Termux wrapper the installer writes only works *before* `su`.)

6. In the menu: press **1** (Detach), and when it asks for the app, type:

```
com.google.android.projection.gearhead
```

Success reads: `detach: com.google.android.projection.gearhead` — **"Changes are applied. No need for a reboot!"** Press **q** to quit.

From now on the Play Store cannot see Android Auto at all: it will never appear in update lists, and "Update all" cannot touch it. Re-check the detach after any AA reinstall.

## Step 6 — Update the OTHER Google apps

AA has a checklist of companion apps, and it judges their **versions**, not just their presence. On a freshly set-up or wiped box, Google App / Maps / Text-to-speech sit at old firmware versions and AA's gate fails (this exact trap cost us a red screen — see Troubleshooting).

1. Open the **Play Store** on the box → profile icon → **Manage apps and device** → **Update all**.
2. **Check the list first:** Android Auto must NOT appear in it. If it does, the detach didn't hold — stop, redo Step 5, and untick AA before updating anything.

## Step 7 — Android Auto developer settings

1. Open **Android Auto** on the box → scroll to **Version** → tap it **10 times** to unlock developer options.
2. In AA's settings / developer options: **Application Mode → Developer**, and tick **Unknown sources**.
3. Top-right **⋮** menu → **Start head unit server**. (Leave it running — this is the service the receiver talks to, on port 5277.)

## Step 8 — Open Headunit (the receiver)

1. Install Open Headunit on the box and open it.
2. First-run wizard: **ANDROID AUTO** → **SELF MODE**.
3. If it nags about the **"Display over other apps"** permission even though the Settings switch is ON (it did for us — the toggle showed on, the app couldn't see it, force-stopping didn't help), grant it from the shell as root and move on:

```
su -c "appops set com.andrerinas.headunitrevived SYSTEM_ALERT_WINDOW allow"
su -c "appops set --uid com.andrerinas.headunitrevived SYSTEM_ALERT_WINDOW allow"
appops get com.andrerinas.headunitrevived SYSTEM_ALERT_WINDOW
am force-stop com.andrerinas.headunitrevived
```

The `appops get` must answer `SYSTEM_ALERT_WINDOW: allow`. Then reopen Open Headunit.

4. Tap **Start Self Mode**.

## Step 9 — The trap screen (do not fall in)

On first connect, AA may show a screen listing its companion apps with a **Download** button ("Update needed"). **Never tap Download** — it updates AA to the latest version and breaks the handshake you just built. Tap **Exit**. That screen is a nag, not a gate; with Steps 5 and 6 done properly it stops appearing.

If instead you get the red **"Something went wrong"** screen listing the four apps, one of them is failing the version gate — it's Step 5 or Step 6. See Troubleshooting.

## Step 10 — First run, and the car

- **Indoors, expect Maps to say "Waiting for location…"** — the box can't see satellites through a roof. That's not a fault. In the car, with sky above it, the box's GPS locks on (ours: Spath Lane, Handforth, satellite view, speed widget live).
- In the car, the box talks to your car screen the way it always did — the difference is the AA session now comes from the box itself.
- Data: the box still needs internet — your phone's hotspot, or a data SIM in the box if it has one.

## Daily use

1. AA → ⋮ → **Start head unit server** (if it says *Stop*, it's already running — leave it, or stop/start for a fresh one).
2. Open Headunit → **Start Self Mode**.
3. Drive.

*(Optional: KN AA Starter is a one-tap launcher that starts AA + the receiver together.)*

## The golden rules

1. **AA stays on 16.9.666314 forever.** Detached, never updated, never "Download" on the trap screen.
2. **Never update the box's firmware** without checking root/modules survive.
3. Change **one module at a time**, reboot between.
4. If you reinstall AA for any reason, **re-check the detach**.

## Troubleshooting — every failure we actually hit

| Symptom | Cause | Fix |
|---|---|---|
| `su` commands: "Permission denied" | The app (Shell/Termux) isn't ticked in Magisk's Superuser list | Magisk → Superuser → tick it. Live immediately, no reboot. |
| Role grant: "Error… Failed" (exit 255) | RoleFix module not flashed yet — the bare command cannot work without it | Do Step 3 first, then Step 4. |
| `cmd role get-role-holders`: "Unknown command" | That subcommand doesn't exist on this build | Verify with `dumpsys role \| grep -i -A3 AUTOMOTIVE` instead. |
| `unzip`: "I/O error" / file not found | The XAPK landed under a display name with spaces and no extension | `ls` the Download folder, use the real name in quotes. |
| Receiver spins, never connects (17.x) | AA 17.x doesn't handshake with these receivers | Uninstall it and install **16.9.666314** exactly (Step 1). |
| "Update needed" screen with Download button | AA's update nag | **Exit.** Never Download. Then make sure Steps 5–6 are done. |
| Red "Something went wrong" screen | A companion app fails AA's version gate | Step 5 (detach) **and** Step 6 (Update all for Google App/Maps/TTS). Detach alone didn't clear it for us; the updates did. |
| Open Headunit loops the overlay-permission popup though Settings shows it ON | The app can't see the appop | Root `appops set` (both forms) per Step 8, verify, force-stop, reopen. |
| `detach`: "inaccessible or not found" | v1.24.0 moves the tool at install time | Run `/data/adb/modules/zygisk-detach/detach` (Step 5). |
| Maps: "Waiting for location…" indoors | No GPS fix through a roof | Not a fault. Test in the car. |
| KN Send shell re-types your last command at the prompt | KN Send quirk after each send | Harmless. Ctrl-C clears it. |
| AA appears in Play's update list | Detach lost (e.g. after an AA reinstall) | Redo Step 5 before updating anything. |

## Undo

1. Magisk → Modules → remove **KN AA Role Fix** and **zygisk-detach** → reboot. (Re-attach AA in the detach menu first if you ever want Play to manage it again — you don't.)
2. Uninstall Android Auto like any app.
3. The box is back to receiving AA from a phone, exactly as it shipped.

## Links

- XDA discussion thread: https://xdaforums.com/t/guide-native-android-auto-running-on-an-ai-box-ottocast-p3-pro-no-phone-in-the-session.4814970/
- Where this solved a live bug report — Open Headunit issue #1408: https://github.com/andreknieriem/open-headunit/issues/1408

## Credits

Built and proven by **KN Purple Workshop** (Kev, with Hal) on a rooted Ottocast P3 Pro, December 2026. Standing on good shoulders: the OpenGApps AndroidAutoOverlay approach; the AndroidAutoStub architecture used by Samsung/HiBy; **j-hc** (zygisk-detach); **André Rinas** (Headunit Revived / Open Headunit, from Michael Reid's original work); **Emil Borconi** (Headunit Reloaded). Android Auto itself is Google's — this tutorial installs Google's own signed build and changes no part of it.

**And the biggest thanks of all: jeppiesh, and his Ottobuzz project.** He's the man who got me rooted in the first place — walked me through it in December 2026 — and he's the inspiration for everything in this tutorial. No root, no RoleFix, no native AA. Top guy. This one's partly his.
