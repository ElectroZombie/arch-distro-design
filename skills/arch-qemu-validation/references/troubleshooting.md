# Troubleshooting — arch-qemu-validation

## A QEMU check cannot find an ISO file

**Cause:** The check searched the outer ISO rather than the live system or `airootfs.sfs`.

**Fix:** Match the check to the artifact layer: ISO contents, live filesystem or final appliance.

## The VM hangs before shutdown

**Cause:** Serial socket, boot mode or shutdown command differs from the test.

**Fix:** Use the serial bridge, enable a deterministic timeout and issue the documented shutdown command.

## A booted system reports no network

**Cause:** The test harness used an incompatible NIC or network backend.

**Fix:** Prefer an explicit virtio NIC and verify DHCP or networkd state before application checks.

## A failed QEMU process leaves the disk busy

**Cause:** QEMU was terminated or killed mid-operation.

**Fix:** Shut down gracefully, close the serial socket and remount or reinitialize only if integrity checks pass.

## Hardware validation starts too early

**Cause:** QEMU checks are incomplete or were skipped.

**Fix:** Return to the 15 ISO or 13 appliance checks and clear every required result before a physical write.
