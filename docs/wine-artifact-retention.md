# Wine artifact retention

The 47 experiment Wine prefixes contain **26.7 GiB of files under
`drive_c/windows`**, out of **51.0 GiB** under `artifacts/` on 2026-12-19.
The directory total includes directory blocks and rounds to 52 GiB in
`du -h`. Battle parity #157 accounts for 11.3 GiB of Wine system files across
20 prefixes. Strategic fidelity accounts for another 7.4 GiB across 13.

Each prefix is a separate Windows environment used to run the original game.
It contains Wine's installed system files, a registry, drive mappings, a user
profile and a game directory at `drive_c/IC2`. Each of the 47 prefixes has
that game directory. Check it for saves and experiment-specific files before
considering any cleanup of a whole prefix.

## What we may need again

| Material | Retention decision |
|---|---|
| Stock Wine system files | `wineboot` can recreate these with the corresponding Wine build and architecture. They are the main cleanup candidate after checking for local additions or patches. |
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

## Before reclaiming Wine system files

Start with one stopped prefix. Inventory its game and user data, registry,
drive mappings and any local changes to the system tree. Compare the system
files with a clean prefix built using the recorded Wine version and
architecture. Verify that every original input and measurement is retained
and that any custom runtime can be recovered. Apply the result only to
prefixes with the same verified setup. Keep symlinks as links during this
work, especially the Wine drive mapping to the host filesystem.

This inventory counted allocated blocks for regular files in the Wine system
trees, deduplicated hard links and skipped symlinks. No reconstruction or
experiment was run for this report. The space figure describes what is on disk
today. The amount safe to reclaim depends on checking the contents against a
reproducible runtime.
