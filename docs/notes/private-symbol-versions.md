# Private symbol versions as rebuild evidence

Note, 2026-11-28.
Found while updating an Arch machine where `qt6-base` went 6.12.0 → 6.12.1
and the AUR package `hyprqt6engine` (a Qt platform theme) was built against Qt 6.11.

## The finding

Qt tags every export of its private API with one ELF symbol version,
`Qt_6_PRIVATE_API` (`Qt_5_PRIVATE_API` for Qt 5).
A binary's version references (`.gnu.version_r`) record, per library, which version tags it imports.
So a binary states whether it is bound to a library's internals,
and that is the question the curated trigger list answers by guessing.

Measured on that machine:

- 153 libraries in `/usr/lib` define a version tag containing `PRIVATE` or `INTERNAL`:
  98 `Qt_6_PRIVATE_API`, 36 `Qt_5_PRIVATE_API`, 8 `GLIBC_PRIVATE`,
  and one or two each from gnutls, nettle, hogweed, dbus, json-c, libtirpc, uuidd and others.
- Of 12 foreign packages, exactly one imports any of them:
  `hyprqt6engine`'s platform theme plugin, 27 symbols from `libQt6Gui.so.6` (owned by `qt6-base`).
  The same package's style plugin and shared library import none.

## What the current design does with that case

`qt6-base` is a shipped trigger with threshold `minor`.

- 6.12.0 → 6.12.1 is below the threshold, so `hyprqt6engine` is not marked,
  though private API carries no promise across patch releases.
- On a minor bump every AUR package that depends on `qt6-base` is marked,
  including applications that use only the public API, which Qt keeps binary compatible across 6.x.

## Proposed rule

- A package that imports a private tag from library L
  is marked on **any** version change of the package that owns L.
  No threshold.
- A package that imports only public tags is not marked for that library.
  Public compatibility plus sonames cover it, and `checkrebuild` already reports broken sonames.

The trigger set then comes from the installed AUR packages' own files, not from a list:
a new Qt plugin in the AUR is covered the day it is installed, and no entry ever goes stale.

## The self-enforcing version of the same idea

dbus names its private tag `LIBDBUS_PRIVATE_1.16.4`, with the exact version in it.
A binary built against 1.16.4 fails to load against 1.16.6,
so the dynamic linker enforces the coupling.
Qt uses one tag for every release, so nothing enforces it; that gap is what Anneal would fill.

## Reading it

- `objdump -p FILE`: the "Version References" section lists `required from <soname>:`,
  followed by the tags.
  `readelf -V FILE` shows the same.
- Map the soname to its owner with `pacman -Qo` on the resolved library path.
- The whole scan above (every library, then every file of every foreign package) took seconds.

## Where it does not reach

- Couplings that are not in the ELF tables:
  Python (`/usr/lib/python3.X/site-packages`, `cpython-3XY` extension tags),
  Perl XS and other runtimes with versioned install paths.
  The evidence there is the package's own install paths, which name the runtime version.
- Libraries that do not version their symbols at all leave no tag to read;
  those still need a curated trigger.
- `-bin` packages that bundle their own Qt import nothing from the system Qt,
  which agrees with filtering `-bin` out today.
- The `PRIVATE|INTERNAL` match is a heuristic: `KSBA_PRIVATE_TESTS` is test-only, for example.

## Open questions

- When to scan: a PostTransaction hook on foreign packages,
  caching each package's private imports per package version, would keep `trigger` a lookup.
- Whether this replaces the curated list for Qt entirely, and what remains of the overrides.
