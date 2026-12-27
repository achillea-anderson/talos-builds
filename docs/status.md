# Status

The present only; rewritten when it changes.

## rpi_cm-radxa_taco

- **To build:** b1 for Talos v1.15.0 (`cm4-taco13`, `cm5-taco13`; kernel 7.3.10,
  siderolabs/pkgs `5d965ca`, kernel ID `c11e955f`). Patch `0001` (JMB585) is dropped: the kernel
  no longer forces 32-bit DMA there. Patch `0002` (MSI-X) is still needed and applies; both
  config options are still unset in Talos. The Raspberry Pi overlay moves from v0.2.2 to v0.3.1
  (newer firmware, U-Boot 2026.10), so the first boot on a board is a test of that too.
- **Current images:** b1 for Talos v1.14.6 (kernel 6.18.63), with its digests in
  `images/rpi_cm-radxa_taco/building.md`. It runs on a CM4 on a TACO v1.3. Not yet
  published: the packages are still private.
- **Registry:** `ghcr.io/achillea-anderson/rpi_cm-radxa_taco/`: kernel, installer-base,
  imager, `installer-cm4-taco13:v1.14.6-b1`, `installer-cm5-taco13:v1.14.6-b1` (private).
- **Reproducibility:** not yet verified by comparing two independent builds.
- **Next:**
  1. Build b1 for v1.15.0, list its digests, test it on a CM4 TACO (SATA, NVMe on MSI-X, clock).
  2. Publish it.
  3. Verify reproducibility.
  4. Test a CM5 on a TACO v1.61 when one is available.
