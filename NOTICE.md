# NOTICE

`fatfs_image` (`Blood-Libs/fatfs-image`) is an independent, clean-room pure Blood implementation of
a Microsoft FAT12 / FAT16 / FAT32 + VFAT Long File Names (LFN) filesystem image codec over `[u8]`,
featuring zero-allocation views/iterators and a canonical in-memory image builder.

## Upstream Reference Studied

- **Project:** `rafalh/rust-fatfs` (crate `fatfs` `0.3.6`)
  - **Repository:** <https://github.com/rafalh/rust-fatfs>
  - **Commit SHAs studied:** `3290f78d73b80e60cf18a6f5a0931fdcfe5b82d3` (crate `fatfs 0.3.6`) and
    `38b3a7950bf0e765e34286d1dfe76c519ee347e2` (`master` trunk inspected for compatibility notes)
  - **Original Author:** Rafał Harabień
  - **Original License:** `MIT`

## Specification Implemented

- **Microsoft Extensible Firmware Initiative FAT32 File System Specification (FATGen103, v1.03)** —
  Boot Sector & BIOS Parameter Block (BPB / EBPB) layout and validation, exact cluster-count
  classification (`< 4085` FAT12, `< 65525` FAT16, `>= 65525` FAT32), FAT32 `FSInfo` sector
  (`0x41615252` / `0x61417272` / `0xAA550000`) and Backup Boot Sector, packed 12-bit / 16-bit /
  28-bit File Allocation Tables, 32-byte 8.3 directory entries, DOS packed date/time with 10ms
  creation precision, Windows NT `DIR_NTRes` lowercase flags, Kanji `0x05 -> 0xE5` escaping, and
  VFAT Long File Name (LFN) UTF-16LE entries with rotated 8-bit short-name checksum validation.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
