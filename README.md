# `fatfs_image` — Pure Blood Zero-Alloc FAT12 / FAT16 / FAT32 + VFAT LFN Filesystem Image Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/fatfs-image/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/fatfs-image/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/fatfs-image@v0.1.0 --name fatfs_image`
> **Docs & Benchmarks:** [blood-libs.github.io/fatfs-image/](https://blood-libs.github.io/fatfs-image/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.100 ms | 0.128 ms | **Blood 1.28× faster** |
| WASM32 `Oz` gz | 6.7 KiB | 28.0 KiB | -76% |
| Native ELF / RSS | 157.1 KiB / 1880 KiB | 321.9 KiB / 2204 KiB | -51% ELF |
| LLVM Tests | 19/19 passed (0.75s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **Microsoft FAT12 / FAT16 / FAT32 + VFAT Long File Names (LFN)**
filesystem image codec operating directly over in-memory `[u8]` slices in pure **Blood `v0.0.26`**,
inspired by `rafalh/rust-fatfs` (`fatfs 0.3.6`) and following the **Microsoft FATGen103**
specification.

## Features

- **Boot Sector / BPB & FAT32 FSInfo (`bpb.blood`):**
  - Zero-alloc Boot Sector parser (`512` / `1024` / `2048` / `4096` byte sectors, `0x55AA`
    signature, `oem_name`, `sectors_per_cluster`, `reserved_sectors`, `num_fats`, `root_entries`,
    `total_sectors_16/32`, `media`, `fat_size_16/32`, CHS geometry, `hidden_sectors`, FAT32
    `root_cluster`, `fsinfo_sector`, `backup_boot_sector`, `ext_flags` active FAT selection,
    `volume_id`, `volume_label`, `fs_type_label`).
  - Exact **Microsoft FATGen103** cluster-count classification (`< 4085` → `Fat12`,
    `< 65525` → `Fat16`, `>= 65525` → `Fat32`) and `FsInfo` parsing/sanitization
    (`0x41615252`, `0x61417272`, `0xAA550000`, `free_count`, `next_free`).
- **FAT Tables & Cycle-Safe Cluster Chains (`fat.blood`):**
  - Direct zero-alloc FAT entry decoding for **FAT12** (12-bit packed entries straddling 512-byte
    sector boundaries), **FAT16** (16-bit LE), and **FAT32** (28-bit masked 32-bit LE).
  - Full sentinel classification (`Free`, `Next`, `Bad`, `EndOfChain`, `Reserved`), volume status
    flags (`dirty`, `io_error`), and `count_free_clusters`.
  - `@derive(Copy)` `ClusterChainIter` with **Brent cycle detection** + hard `total_clusters` step
    bounds (immune to self-loops and cyclic FAT tables with 0 heap allocations), plus zero-copy
    `FileChunkIter` streaming contiguous cluster slices.
- **8.3 Directories & VFAT Long File Names (`dir.blood`):**
  - Full 32-byte directory entry parsing: attributes (`READ_ONLY`, `HIDDEN`, `SYSTEM`, `VOLUME_ID`,
    `DIRECTORY`, `ARCHIVE`, `LFN = 0x0F`), DOS `DosDate` / `DosTime` (10ms creation precision),
    FAT32 `hi<<16|lo` cluster joining, Windows NT `DIR_NTRes` lowercase flags (`0x08`/`0x10`),
    Kanji `0x05 -> 0xE5`, skip of deleted (`0xE5`) and `VOLUME_ID` entries, and `0x00` termination.
  - Complete **VFAT LFN** reconstruction (13 UTF-16LE code units/slot across up to 20 slots,
    rotated 8-bit `lfn_checksum` validation with safe fallback to 8.3 on mismatch, and lossy
    UTF-16 → UTF-8 conversion including surrogate pairs via zero-alloc `name_utf8_into`).
  - `DirEntryIter` (both fixed FAT12/FAT16 root regions and cluster-chain directories),
    case-insensitive `find_path("/a/b/c.txt")`, and zero-alloc `read_file_into` / `file_chunks`.
- **Canonical In-Memory Image Formatter / Writer (`writer.blood`):**
  - `FatImageBuilder` (`format_fat12`, `format_fat16`, `format_fat32`, `new`) generating
    100% FATGen103-compliant images readable by `fatfs 0.3.6`: nested subdirectories (with `.`/`..`
    and multi-cluster growth), 8.3 & Unicode VFAT LFN entries with collision-free short aliases,
    multi-cluster and intentionally fragmented files (`add_file_fragmented`), FAT32 `FSInfo` +
    Backup Boot Sector, and both full-size `finish()` and compact `finish_compact()` outputs.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/OS/clock I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation reads:** `FatVolumeView`, `ClusterChainIter`, `FileChunkIter`,
  `DirEntryIter`, and `DirEntry` are all `@derive(Copy)` and perform **0 heap allocations** —
  proven by `@budget(max_heap_allocs: 0)` unit tests across FAT12/FAT16/FAT32 and across the full
  280 KiB benchmark fixture in the Blood BIR VM.

## Installation

Add `fatfs_image` to your `package.blood`:

```blood
Package {
    name: "my_disk_tool"
    src: "."
    deps: [
        Dep { name: "fatfs_image", git: "https://github.com/Blood-Libs/fatfs-image", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Reading, Directory Walking & VFAT LFN Decoding

```blood
let vol: fatfs_image.FatVolumeView = fatfs_image.FatVolumeView.parse(image_bytes)?
let entry: fatfs_image.DirEntry = vol.find_path("/docs/Quarterly Financial Report 2026.txt")?

let name_buf: [u8; 768] = [0u8; 768]
let name_len: u64 = entry.name_utf8_into(mut name_buf)?

let payload_buf: [u8; 4096] = [0u8; 4096]
let read_len: u64 = vol.read_file_into(entry, mut payload_buf)?

// Or stream arbitrarily large multi-cluster files zero-copy:
let chunks: fatfs_image.FileChunkIter = vol.file_chunks(entry)?
loop {
    let .Some(chunk) = chunks.next()? else { break }
    let _ = chunk.len()
}
```

### Building FAT12 / FAT16 / FAT32 Images in Memory

```blood
let b: fatfs_image.FatImageBuilder = fatfs_image.FatImageBuilder.format_fat12(192u32, 1u8)?
b.set_volume_label("MY_VOLUME")
b.set_volume_id(0x2026_1231u32)
b.add_file("README.TXT", "Hello from pure Blood!")?
b.add_file("i18n/café-résumé-2026.md", "Unicode VFAT LFN support")?
b.add_file_fragmented("data/multi_cluster.bin", big_payload, 3u32)?
let disk_image: Vec<u8> = b.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `FatError` taxonomy + checked `u64` math & slice helpers |
| `bpb.blood` | `FatType` (FATGen103), `FsInfo` (`0x41615252`/`0x61417272`/`0xAA550000`), `Bpb` parser & geometry |
| `fat.blood` | `FatEntry`, `FatVolumeView`, FAT12/16/32 table decoding, Brent cycle-safe `ClusterChainIter`, zero-copy `FileChunkIter` |
| `dir.blood` | `DosDate`/`DosTime`, `lfn_checksum`, `DirEntry`, `DirEntryIter`, zero-alloc UTF-16→UTF-8 `name_utf8_into`, `find_path`, `read_file_into` |
| `writer.blood` | `FatBuilderConfig` & `FatImageBuilder` (`format_fat12`/`format_fat16`/`format_fat32`, LFN, fragmented files, `finish`/`finish_compact`) |
| `fatfs_tests.blood` | 15 unit tests covering FAT12/16/32, 512B sector-boundary FAT12 entries, multi-cluster dirs, FSInfo, active FAT, LFN edge cases, cycles, and errors |
| `property_tests.blood` | 4 tests: `@budget(max_heap_allocs: 0)` proofs for FAT12/16/32, `std.Tape` round-trip suites, and zero-trap fuzzing |

## Feature Parity vs Upstream (`rafalh/rust-fatfs` `0.3.6`)

| Feature | Status | Notes |
|---|---|---|
| FAT12 / FAT16 / FAT32 BPB & FATGen103 Classification | Full | Validates 512–4096B sectors, power-of-2 clusters, FAT32 FSInfo & non-mirrored active FAT |
| FAT12 12-bit Packed / FAT16 / FAT32 28-bit Tables | Full | Zero-alloc direct slice reads across sector boundaries; Brent cycle detection beyond upstream |
| 8.3 & VFAT LFN Directories + Rotated Checksum | Full | Zero-alloc `DirEntryIter` & `name_utf8_into` (`fatfs 0.3.6` allocates `Vec<u16>` + `String` per entry) |
| Case-Insensitive Path Lookup & File Reading | Full | `find_path`, `read_file_into`, and zero-copy `file_chunks` (`0` heap allocations) |
| In-Memory Formatting & Image Writing | Full | `FatImageBuilder` (`format_fat12`/`16`/`32`, LFN, fragmented chains, FSInfo, backup boot sector) |
| In-Place Mutable Block-Device Read/Write | Out of scope | Designed as an immutable zero-alloc image view + canonical image builder (`caps: []`, zero I/O) |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `fatfs` 0.3.6 using identical fixtures, identical FNV-1a 64-bit output checksums (`3422907439680949901`), ABBA interleaving, and `5×` liveness gates. Full harness and all 180 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 175-fatfs-image Benchmark Workload (Microsoft FAT12 / FAT16 / FAT32 + VFAT LFN Images)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.100 ms/call | 0.128 ms/call | **Blood 1.28× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1880 KiB | 2204 KiB | -15% |
| **Native ELF binary** (stripped release) | 157.1 KiB | 321.9 KiB | -51% |
| **Release build time** (cold) | 1.8s | 3.4s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.107 ms/call | 0.159 ms/call | **Blood 1.48× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 16.9 KiB / **8.1 KiB** | 76.4 KiB / 29.8 KiB | -73% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 12.4 KiB / **6.7 KiB** | 65.4 KiB / 28.0 KiB | -76% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=19 executed=19 passed=19 failed=0 skipped=0 refused=0` (0.75s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.28× faster natively** (`0.100 ms` vs `0.128 ms`) and **Blood is 1.48× faster in WASM32** (-76% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -15% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->
