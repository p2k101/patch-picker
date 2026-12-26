# Patch Picker for MiniNova

**Open it: https://p2k101.github.io/patch-picker/**

A free, simple patch browser and backup tool for the Novation MiniNova. One web page, nothing to install.

- Browse all 384 patches by name, filter by type (Bass, Lead, Pad…), search, star favourites
- Click to switch patches, or step through with ← →
- Add `.syx` packs and audition them without touching the synth's memory
- Back up the whole synth to one file, restore it, or save a patch to an empty slot

## Guide

**[Illustrated guide](https://p2k101.github.io/patch-picker/#help)** with drawings of which buttons to press on the synth, in English and Polish. The text version:

### Before you start

- You need a computer with Chrome or Edge. Safari, iPhone and iPad will not work.
- Install the Novation USB driver from Novation's MiniNova downloads page (link below): “Novation USB Driver 3.1” on Mac, the newest “novationusbmidi” installer on Windows. Restart the browser afterwards.
- Connect the MiniNova straight to the computer with a USB cable that carries data, and switch it on.
- Close other programs that use the MiniNova (DAW, Librarian, Editor). On Windows only one program may be able to use it at a time.
- Driver downloads: https://downloads.novationmusic.com/novation/synthesisers/mininova

### 1. Connect

- Press Connect and choose Allow when the browser asks about MIDI devices. The dot turns green.

### 2. Back up first

- Press Back up on this page. It now waits for the synth.
- On the MiniNova press MENU, then PAGE ► until you see Dump, then OK.
- Press PAGE ► until you see Dump All, then OK. If it asks “OK?”, press OK again. The menu closes by itself if you wait too long.
- The synth shows nothing while it sends. Watch the counter here: it takes about a minute to reach 384.
- A .syx file is downloaded. Keep it somewhere safe. Patch names now appear on the page.

### 3. Find and play

- Click a patch to switch to it. ← → step through the list. Filter by type, search, or star your favourites.
- Press Add .syx to load packs you downloaded. If a pack is a .zip or .rar, unpack it first.
- Clicking a pack patch is only an audition: the synth's memory does not change. Unsaved knob changes to the current sound are lost when you switch patches.
- Start with the volume low. Some packs are very loud.

### 4. Keep a patch

- On the MiniNova: MENU → Global → Protect → Off.
- Play the pack patch, press Save to synth… and choose an empty slot. Only empty slots are offered, and only after a full backup. The original patch is saved, without knob changes.
- Check the name on the synth's screen, answer the question, then set Protect back to On.

### 5. Restore a backup

- Restore overwrites all 384 patches. Make a fresh backup first, set Protect to Off, then choose a full backup file.
- It takes about 80 seconds. Do not unplug anything or close the page. Then switch through a few patches and set Protect back to On.
- This function is new and has been tested only in simulation so far.

### If something goes wrong

- MiniNova not found: check the cable and the driver, avoid USB hubs, switch the synth off and on, close other music programs, reload the page.
- MIDI access was blocked: click the icon left of the address, allow MIDI devices, reload.
- The backup counter stays at 0: press Back up here first, then repeat Dump All, and make sure you confirmed with OK. “DmpCrPch” sends only one patch.
- The backup stopped early: just run it again. Nothing on the synth was changed.
- “Memory Protect!” or the old name after saving: Protect is still On.
- No sound after a click: check the volume and that the synth receives on MIDI channel 1.
- My names or packs are gone: they are stored in this browser only. Clearing site data or using another browser starts fresh. Your .syx files stay on your disk.

You can also download `index.html` and open it locally.

## Good to know

- No patches are included. Get packs from their authors; links are on the page.
- Everything stays in your browser. Nothing is uploaded.
- Developed on macOS; Windows is untested. Reports are welcome.
- This is a hobby project shared as is, with no warranty and no promise of support. Keep your backups.

Not affiliated with or endorsed by Novation. MiniNova is a trademark of its owner.

MIT License.
