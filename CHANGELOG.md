# Changelog

All notable changes to **NijiN.WaveletRawDec (`nijinWVDC`)** are documented in this file.

## v0.4.0 — 2026-12-06

### Performance (100% Bit-Exact)
- **TicoRAW Entropy Hot-Loop Acceleration (`src/ticoraw_dec.cpp`)**:
  - Added register-resident 64-bit MSB bit-reservoirs (`FastMsbReader`) for GCLI, magnitude data, and sign subpackets.
  - Added single-shot unary GCLI decoding (`bw <= 20` bounded single refill), 8-group zero-skip (`ARM64 NEON` `vmax_u8` / `x86-64 SSE2` `_mm_max_epu8` vertical prediction + 8-group `g == k` zero fast-path), and compile-time `consteval` `n_bits ∈ {1, 2}` LUTs (`kNib1Lut`, `kDeint2Lut`).
  - Preserves existing runtime-dispatched x86-64 AVX2/SSE2 and ARM64 NEON fused vertical 5/3 IDWT + Star-Tetrix RCT + Fliproot NLT pipelines with `0`-bit-diff parity against `v0.3.0`.
  - Measured Apple M1 Max speedup vs `b5ea6b7`: Nikon Z 8 `.jxs` (`8268x5512`) `222.74 -> 149.72 ms/frame` (`1.49x` single-thread) and `34.73 -> 22.61 ms/frame` (`1.54x` multi-thread, `44.22 fps`); Nikon Z 8 `.NEV` clip `34.83 -> 23.54 ms/frame` (`1.48x`, `42.49 fps`); Nikon Z 8 `HE*` `.jxs` (`8280x5520`) `287.65 -> 238.21 ms/frame` (`1.21x` single-thread).
- **TicoRAW ROI Slice-Window Skipping (`src/ticoraw_dec.cpp`)**:
  - Restricted Stage 1 slice decoding to the exact vertical 5/3 IDWT support window `[s_beg, s_end)` whenever `CropRect` (`has_crop`) is active, yielding bit-exact top, mid-frame, and bottom trailing-tile ROI decoding without decoding out-of-window slices.

### Container & Metadata Fixes
- **EXIF 2.3 High-ISO (`> 65535`) Resolution (`src/tiff_internal.h`, `src/arw_container.cpp`, `src/nev_container.cpp`)**:
  - Added `resolve_exif_iso_u32()` supporting `SensitivityType (34864)` with `StandardOutputSensitivity (34865)`, `RecommendedExposureIndex (34866)`, and `ISOSpeed (34867)` when legacy `PhotographicSensitivity (34855)` saturates at `65535`.
- **`.NEV` True 14-Bit Sensor WhiteLevel/BlackLevel & Probe Fixes (`b5ea6b7`)**:
  - Derived true 14-bit sensor WhiteLevel/BlackLevel on `.NEV` DNG export, broadened ARW/NEF session probes, and parsed `.NEV` `tkhd` orientation.

### Compatibility
- Public C++20 (`include/nijinWVDC.h`) and pure C99 (`include/nijinWVDC_c.h`) ABIs remain backward-compatible (`SOVERSION 0`).

## v0.3.0 — 2026-11-18

- Migrated to C++20 (`<bit>`, `std::span`, `consteval` topology & LUTs) and fused Stage 1.5/2/3 pipelines (on-demand 4-row vertical 5/3 IDWT ring -> Star-Tetrix RCT -> baked Fliproot NLT LUT -> direct ROI emission).
- Added first-principles `WaveletQuantProfile` (`--quant`) telemetry and Sony/Nikon optical focus distance (`SubjectDistance`) metadata decoding.
- Added local multi-platform release packager (`scripts/package_release.py`) shipping `macos-arm64`, `linux-x86_64`, and `windows-x86_64`.

## v0.2.0 — 2026-11-17

- Added `MediaReader`, `DecoderSession`, pure C99 FFI ABI (`nijinWVDC_c.h`), runtime-dispatched x86-64 AVX2 & ARM64 NEON SIMD kernels, Sony ARW6 (`"A000"`) 1-tile and 4-tile decoder, and calibrated DNG 1.4 writer.
