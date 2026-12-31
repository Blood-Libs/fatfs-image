# Changelog

All notable changes to `fatfs_image` (`Blood-Libs/fatfs-image`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Checked Binary Helpers (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `FatError` covering Boot Sector/BPB validation,
    FAT32 FSInfo signatures, FAT cycles/bad/free/OOB clusters, premature EOC, path/directory
    constraints, caller buffer sizing, and builder capacity limits.
- **BPB / Boot Sector & FSInfo (`bpb.blood`):**
  - `FatType` with exact Microsoft FATGen103 cluster-count classification (`< 4085` FAT12,
    `< 65525` FAT16, `>= 65525` FAT32).
  - Zero-alloc `Bpb.parse` supporting `512`/`1024`/`2048`/`4096`-byte sectors, `1..=128`
    sectors/cluster, FAT12/16/32 extended BPB fields, non-mirrored active FAT selection, and
    `FsInfo.parse` / `FsInfo.sanitized` (`0x41615252`, `0x61417272`, `0xAA550000`).
- **FAT Tables & Cycle-Safe Cluster Chains (`fat.blood`):**
  - Zero-alloc `@derive(Copy)` `FatVolumeView` reading 12-bit packed FAT12 entries (including
    across 512-byte sector boundaries), 16-bit LE FAT16 entries, and 28-bit masked FAT32 entries.
  - `@derive(Copy)` `ClusterChainIter` with Brent cycle detection + `total_clusters` step guard,
    `FileChunkIter` zero-copy cluster streaming, `status_flags`, and `count_free_clusters`.
- **8.3 & VFAT LFN Directories (`dir.blood`):**
  - `DosDate` / `DosTime` codec (with 10ms creation precision), rotated 8-bit `lfn_checksum`,
    lossy UTF-16 → UTF-8 decoder (with surrogate pairs), Windows NT `DIR_NTRes` lowercase flags,
    and Kanji `0x05 -> 0xE5` support.
  - `@derive(Copy)` `DirEntry` and `DirEntryIter` (fixed FAT12/16 root & cluster-chain
    subdirectories), `name_utf8_into` / `short_name_utf8_into`, case-insensitive `find_path`,
    and zero-alloc `read_file_into`.
- **Canonical In-Memory Image Builder (`writer.blood`):**
  - `FatImageBuilder` (`format_fat12`, `format_fat16`, `format_fat32`, `new`) with nested
    subdirectories, multi-cluster directories, 8.3 & Unicode VFAT LFN generation with collision
    resolution, fragmented file allocation (`add_file_fragmented`), FAT32 FSInfo & Backup Boot
    Sector, and `finish()` / `finish_compact()`.
- **Verification Suite (`fatfs_tests.blood`, `property_tests.blood`):**
  - 19 tests covering FAT12/FAT16/FAT32, 512B sector-boundary FAT12 entries, multi-cluster dirs,
    non-mirrored FAT32 active FAT, LFN exact-13/26/105-char & Unicode edge cases, cycle/bad/free
    rejection, `@budget(max_heap_allocs: 0)` proofs across FAT12/16/32, `std.Tape` round-trip
    property tests, and zero-trap fuzzing.
