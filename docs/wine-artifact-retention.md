# Wine artifact retention

Before cleanup on 2026-12-19, the 47 experiment Wine prefixes contained
**26.7 GiB of files under `drive_c/windows`**, out of **51.0 GiB** under `artifacts/`.
The directory total includes directory blocks and rounds to 52 GiB in
`du -h`. Battle parity #157 accounts for 11.3 GiB of Wine system files across
20 prefixes. Strategic fidelity accounts for another 7.4 GiB across 13.

Each prefix is a separate Windows environment used to run the original game.
It contains Wine's installed system files, a registry, drive mappings, a user
profile and a game directory at `drive_c/IC2`. Each of the 47 prefixes has
that game directory. Check it for saves and experiment-specific files before
considering any cleanup of a whole prefix.

The cleanup reclaimed **about 20.6 GiB net**. It removed 29,694 stock files
from 42 prefixes after matching them byte for byte to the installed Wine 10.0
packages. The recovery bundle retains all 707 distinct file contents with
their SHA-256 digests and per-path metadata. All affected game directories and
registries were verified after cleanup. The fleet actions #174 and restrictions
#85 prefixes were excluded under their retention instructions.

## What we may need again

| Material | Retention decision |
|---|---|
| Stock Wine system files | `wineboot` can recreate these with the corresponding Wine build and architecture. The recovery bundle can restore the exact removed bytes independently of the installed Wine version. |
| Registry, drive mappings, fonts and other environment settings | Keep the environment fingerprint and enough private configuration to reconstruct a prefix that differs from the baseline. Retain the current prefix where reconstructing its settings has yet to be verified. |
| Starting and resulting saves, native snapshots, RAM captures, traces, logs and other measurements | Retain the actual files under the repository's evidence rules. Keep the approved private location for restricted material. The [archive policy](../CLAUDE.md) also requires tracked measurements and hashes where applicable. |
| Game and probe inputs | Keep the exact fixture and source pins, build or patch recipe and executable identity. Retain any unique private input or patched executable whose reconstruction has yet to be verified. |

The tracked reports record what was observed and cite supporting evidence.
Battle parity and strategic fidelity have documented uploads of selected
evidence. Both receipts exclude the Wine runtime trees and describe the scope
of archive verification. Each experiment also has private material with its
own retention rules.
[Battle parity receipt](../runs/experiments/data/run-exp-battle-parity157/README.md)
and [strategic fidelity receipt](../runs/experiments/data/run-exp-strategic-fidelity/README.md).

## What can be repeated

A fresh runtime can be provisioned from the
[Wine setup notes](wsl-setup.md). A comparable experiment needs the original
starting save, exact game and patch version, recorded seed or RNG state,
order sequence or probe, and the Wine, font and display settings described in
the [environment fingerprint](environment.md#environment-fingerprint-2026-10-10).
Differential tests also need the exact remake commit and adapter version.
An exact replay depends on the specific experiment's recorded controls.
Keep the original observations so a replay can be compared with them. The
fleet overflow #174 checkpoint requires preserving its retained measurements
without rerunning them.

## Restoring a cleaned prefix

Keep the local recovery bundle at `artifacts/.wine-stock-recovery-2026-12-19/`.
It holds the shared file contents, a private manifest and the restore tool.
Restore the needed prefix before running it again. From the repository root,
set `PREFIX` to the prefix's directory relative to `artifacts/`, then run:

```bash
RECOVERY=artifacts/.wine-stock-recovery-2026-12-19
python3 "$RECOVERY/wine_stock.py" restore --root artifacts \
  --backup "$RECOVERY" --prefix "$PREFIX"
```

Omit `--prefix` to restore all recorded paths. The tool verifies recovery
digests and refuses to overwrite a file with different contents. A full
707-file restore and a second invocation were tested in a temporary directory.
The test checked file contents, modes and modification times. No game or
experiment was run.

For further cleanup, work on stopped prefixes. Verify package matches, keep
an exact recovery copy, and test restoration before pruning. This cleanup
covered regular files in `drive_c/windows/system32` and `syswow64`. It skipped
symlinks, hard-linked files, and files with extended attributes. Treat game and
user data, registry settings, and unmatched system files as separate items
with their own retention requirements.
