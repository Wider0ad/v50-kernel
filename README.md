# v50-kernel

GitHub Actions build of the SWEET XNU 8796 kernel for the LG V50 ThinQ
(flashlm / LM-V500N, SM8150) with:

- **Touch**: Synaptics S3707/S3706 TouchComm driver (SE17 I2C 0x20,
  GPIO55/56, reset GPIO54, power GPIO59/152, IRQ GPIO122 — the V50 DTS and
  the LG G8X use the same wiring). Ported from the mh2lm TouchComm driver.
- **Volume up**: PM8150 (SID 0) GPIO6 at RT 0xc510 instead of the Xiaomi
  sweet PM6150L (SID 4) GPIO4; power = PON KPDPWR, volume down = PON RESIN.

Run the `build-v50-kernel` workflow; download the `v50-kernel` artifact
(kernel.macho) and `build-log` if something fails.
