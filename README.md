# LSB Image Steganography in C

A command-line steganography tool written in C (C99) that hides and extracts secret `.txt` files inside uncompressed 24-bit `.bmp` images using Least Significant Bit (LSB) substitution.

## Overview

The program supports two modes:
- **Encode (`-e`)**: Validates the source `.bmp` image and secret `.txt` file, verifies pixel capacity, copies the 54-byte BMP header untouched, embeds metadata and secret payload into pixel LSBs, and copies the remaining image bytes to the output stego BMP.
- **Decode (`-d`)**: Reads the stego `.bmp` image, verifies the embedded magic string (`#*`) and `.txt` extension metadata, extracts the secret file size, and reconstructs the original text file.

## Project Structure

- `main_3.c` — Command-line mode dispatch (`-e` / `-d`), file lifecycle orchestration, and cleanup on failure.
- `encode.h` / `encode.c` — BMP header validation, capacity checking, and LSB encoding routines.
- `decode.h` / `decode.c` — Magic string verification, metadata extraction, and LSB decoding routines.
- `common.h` / `common.c` — Shared constants (`MAGIC_STRING`, `MAX_FILE_SUFFIX`, `BMP_HEADER_SIZE`) and filename suffix validation (`has_suffix`).
- `Makefile` — Builds the project with `gcc -Wall -Wextra -std=c99 -g`.

## Stego Payload Layout

Data is embedded sequentially starting at byte offset `54` (immediately after the BMP header), storing 1 bit per image byte (MSB-first):

1. **Magic String (`#*`)** — 2 bytes (16 image bytes) to identify stego images.
2. **Secret File Extension Size** — 32-bit `uint` (32 image bytes), validated against `MAX_FILE_SUFFIX` (`4`).
3. **Secret File Extension (`.txt`)** — 4 bytes (32 image bytes).
4. **Secret File Size** — 32-bit `uint` (32 image bytes).
5. **Secret File Data** — `size_secret_file` bytes (`size_secret_file * 8` image bytes).

## Compilation & Usage

### Build

```bash
make
