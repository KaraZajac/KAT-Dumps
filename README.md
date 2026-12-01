# KAT Dumps

The firmware library of [KAT](https://github.com/KaraZajac/KAT), the Keyfob Analysis Toolkit: every firmware and
memory image KAT has collected, organized, for KAT and for anyone else. Clone it, or browse it on the KAT site:
[Firmware](https://kat.karazajac.io/firmware.html) and [ECU tuning files](https://kat.karazajac.io/ecu_files.html).
The Sub-GHz recordings are in [KAT-Recordings](https://github.com/KaraZajac/KAT-Recordings).

## `ecu-files/` — engine-ECU reads and maps, by make

One tree, `<Make>/<car or ECU>/<files>`, built from two collections of ECU tuning files that are publicly
available on the internet, rehosted as they were given, nothing left out: a mirror of
[youyoukiller.free.fr/ECU](http://youyoukiller.free.fr/ECU/) (2026-11-25) and the DUMPS collection (a 38-part
RAR archive, 2026-12-01). Original reads, modified maps, photos, notes and tool files, with their VINs and
other data as they were.

- Every archive inside them (zip, rar and 7-Zip, at any depth, also those named like an ECU file) is
  unpacked into a folder of its own name; only the 10 that are damaged in the source or need a password
  are kept packed, as given.
- Car and ECU folders keep their original names; only the make level is added, with make names unified.
  Sets that were sorted by theme keep their name under each make (`Audi/AUTO/…`, `Audi/new EDC16 files/…`).
  A car in both collections is kept twice, marked `(DUMPS)` and `(youyoukiller)`.
- `Volkswagen Group/` and `PSA Group/` hold items known only by a group part number; `Various makes/` what
  names no make at all (an ECU name, a DOS-era short name); `Marine/`, `GM/` and `Documents/` the rest.
- [`ecu-files/MANIFEST.tsv`](ecu-files/MANIFEST.tsv): every file's path, size, SHA-256 and where it was in
  what was given, archive by archive (`DUMPS.part01-38.rar > Audi.rar > Audi/A3/x.zip > file.ori`).

## `firmware/` — key fobs and car modules, by make

The images on the Firmware page: key-fob firmware templates (virgin PCF79xx renewal files from
[transpondery.com](https://www.transpondery.com/projects/pcf79xx-files.html), credited there), car-module images
(body modules, RFAs, BSIs) from research partner Tomasz Drewczynski and from KAT's testers, engine-ECU and
immobiliser reference dumps, and key transponder reads. The module images came from people, not from the
internet, so what could identify their car (VINs, remote keys, fob IDs) is blanked; KAT's
`docs/data/firmware.json` gives the offset and length of every blanked span.

Everything is stored with `.gitattributes` `* binary`: git converts nothing.
