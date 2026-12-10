# Firmware unpackers: unblob, binwalk

Fetched 2026-12-10 (GitHub API + READMEs). Track 2's paper must describe "firmware unpacking and artifact
extraction". Run in WSL Ubuntu-24.04. No Docker (tollgate C3).

## unblob (onekey-sec/unblob): recommended primary

- Licence **MIT**. Latest release **26.11.26** (2026-11-27), CalVer. Wheels:
  `unblob-26.11.26-cp311-abi3-manylinux2014_x86_64…whl`, i.e. **Python ≥ 3.11** (WSL has 3.12.3).
- README: "unblob parses unknown binary blobs for **78+ archive, compression, and file-system formats**,
  extracts their content recursively, and carves out unknown chunks." Formats include "SquashFS, JFFS2,
  UBI/UBIFS, ext, CPIO, ZIP, 7-Zip, gzip, XZ, LZMA, LZ4". "Precise chunk detection — identifies both start and
  end offsets"; "Unknown chunk carving … automatically identifying null/`0xFF` padding"; "Extensible plugin
  system … `--plugins-path`".
- **Ubuntu install (verbatim):**
  ```
  pip install unblob
  sudo apt install android-sdk-libsparse-utils e2fsprogs p7zip-full unar zlib1g-dev liblzo2-dev lzop lziprecover libhyperscan-dev zstd lz4
  curl -L -o sasquatch_1.0.deb "https://github.com/onekey-sec/sasquatch/releases/download/sasquatch-v4.5.1-6/sasquatch_1.0_$(dpkg --print-architecture).deb"
  sudo dpkg -i sasquatch_1.0.deb && rm sasquatch_1.0.deb
  unblob --show-external-dependencies
  ```
  (`sudo apt install unblob` is listed under **Kali Linux**, not Ubuntu.)
- **Usage:** `unblob [OPTIONS] FILE`. Key flags: `-e/--extract-dir`, `-d/--depth` (default 10),
  `-n/--entropy-depth`, `-p/--process-num`, **`--report PATH` ("Write a JSON metadata report to this file.")**,
  `-k`, `--delete-extracted-files`.
- **Gotcha:** OpenWrt images are SquashFS, so the **sasquatch** step is mandatory for the main evaluation
  data. Test it on one OpenWrt sysupgrade image first.
- The `--report` JSON (chunk offsets, formats, entropy) is natural provenance for "evidence came from file X at
  offset Y". It feeds CycloneDX `evidence.occurrences`.

## binwalk v3 (ReFirmLabs/binwalk): secondary or cross-check

- Licence **MIT**. Latest GitHub release **v3.1.0 (2024-10-31)**; repo last push 2026-08-11. "re-written in Rust
  for speed and accuracy". Release has **no Linux binary asset**.
- README install options: "build a Docker image" (unavailable here), "installed via the Rust package manager"
  (Cargo; see wiki "Cargo Installation"), or "compile from source". Extraction dependencies are in the wiki (not
  fetched; gap G13).
- Usage: `binwalk <firmware.bin>`; entropy analysis to "identify unknown compression or encryption", useful to
  label **encrypted firmware** as "unverifiable" (a limitation Track 2 asks you to discuss).
- Ubuntu's own apt `binwalk` package may be the older Python v2 line (not verified; gap).

## Encrypted firmware

Neither tool decrypts vendor-encrypted images. A high-entropy, no-chunk result should map to the verdict
**"unverifiable"**, not "pass". Track 2 lists "encrypted firmware" as a limitation to discuss.
