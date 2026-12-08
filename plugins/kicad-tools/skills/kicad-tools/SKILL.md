---
name: kicad-tools
description: Inspect or edit the exact live KiCad PCB and check or export saved PCB and schematic files.
---

Use live discovery to obtain the editor socket and exact PCB path. Then read
the live footprint UUIDs and positions. The same filename in a different
editor or directory is not the same target.

Preview a requested footprint move batch, then submit the same fingerprint
for one interactive approval. Never save for the user, and do not imply that
traces follow a moved footprint. If KiCad is busy or the result is uncertain,
read the live board again before proposing any further edit.

On the verified 10.99 build, schematic notes can be previewed and applied
on the exact open root sheet only. No other schematic edits are supported.
KiCad can rewrite older files when opening them even without a Save command.

DRC, ERC, STEP, and PDF tools run on saved files only. They must not be used
as proof of the condition of an unsaved live document. Do not replace IPC
with SWIG or simulated UI input when a capability is missing.
