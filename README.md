# Ruan Fixes packs

**Looking for a fix for your tablet? Don't download anything here.** Open **Settings > Ruan Fixes** on the tablet. It finds the packs
that fit your build and installs them for you.

Looking for the ROM itself? It is on the [`main` branch](https://github.com/F-e-n-y-x/oneui-ruan-rom).

## What this branch is

The Ruan Fixes app on every tablet reads this branch directly:

1. It downloads `index.json`, the list of packs, and checks it against the signature in `index.json.sig`.
2. It offers only the packs meant for the tablet's build.
3. It checks each pack's SHA-256 before installing. A changed file is refused.

Packs are small Magisk modules in `packs/`. When a ROM build already contains a fix, the tablet removes that pack.

## Current packs

| Pack | What it does | Needs build |
|---|---|---|
| Fast charging indicator | Shows "Fast" or "Super fast charging"; the charging bolt no longer goes missing | b40 |
| Quick Share | Finds nearby Galaxy devices and sends to them | b40 |
| Ruan Fixes 3.2 | Adds the add-ons section and the Wireless ADB switch | b40 |
| Android Auto (add-on) | Lets Android Auto work with a car over USB | b40 |
| Samsung Flow (add-on) | Lets Samsung Flow open on a rooted tablet | b38 |

Three more packs exist only for builds older than b40. `index.json` always has the exact list.

## For maintainers

> [!CAUTION]
> A push to this branch reaches users' tablets. Never edit `index.json` or anything in `packs/` by hand: the signature or a checksum
> stops matching, and every tablet refuses the update.

Packs are added, signed and checked with `port/scripts/fixpack.py` in the ROM's source repository. Run its `verify` command before every push.
This README is not signed, so it is safe to edit.
