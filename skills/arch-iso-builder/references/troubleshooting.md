# Troubleshooting — arch-iso-builder

## `mkarchiso` fails immediately

**Cause:** The host is not Arch Linux or required tooling is absent.

**Fix:** Install `archiso`, confirm the Arch host and rerun the profile preflight.

## ISO is missing the frozen repo

**Symptom:** `/opt/repo` or the configured repo path is absent.

**Cause:** Repo overlay was not copied into the profile.

**Fix:** Generate `builder/repo-packages.txt`, build the frozen repo, and copy it into `airootfs/opt/repo`.

## ISO builds but does not boot

**Symptom:** BIOS or UEFI fallback fails in QEMU.

**Cause:** Boot mode or partition layout is incomplete.

**Fix:** Test BIOS and UEFI separately; verify `efibootimg`, GRUB/systemd-boot, and profile boot mode settings.

## Installer assets are missing at runtime

**Symptom:** `/installer/` does not exist in the live session.

**Cause:** Installer assets were not included in the overlay.

**Fix:** Copy payload, manifest loader and appliance builder into the ISO overlay before building.

## Destructive cleanup runs unexpectedly

**Cause:** An unguarded `rm -rf` or profile clean step is active.

**Fix:** Stop, inspect paths, and require explicit confirmation for destructive operations.
