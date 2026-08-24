# RLE Compressor and Decompressor

A small C command-line utility that performs run-length encoding (RLE) on standard input and writes encoded or decoded bytes to standard output.

## Overview

The compressor groups consecutive identical bytes into pairs containing the byte value and its run count. The decompressor reads those pairs and recreates the original byte stream. The program is designed for use with shell redirection and pipelines.

## Features

- Byte-oriented run-length compression.
- Matching decompression mode.
- Standard input and standard output workflow.
- No external library dependencies.

## Build

```bash
gcc -std=c11 -Wall -Wextra compressor.c -o rle
```

## Usage

### Compress

```bash
./rle compress < input.bin > output.rle
```

### Decompress

```bash
./rle decompress < output.rle > restored.bin
```

### Verify a Round Trip

```bash
./rle compress < input.bin | ./rle decompress > restored.bin
cmp input.bin restored.bin
```

## Encoded Format

Each run is emitted as two bytes:

```text
[repeated byte][run count]
```

For example, a run of five `A` bytes is represented by the byte `A` followed by a byte whose numeric value is `5`. The encoded output is binary data and should not be expected to display meaningfully in a text terminal.

## Command Interface

| Command | Behavior |
|---|---|
| `./rle compress` | Reads raw bytes from standard input and writes RLE pairs. |
| `./rle decompress` | Reads RLE pairs from standard input and writes reconstructed bytes. |

The executable requires exactly one mode argument: `compress` or `decompress`.

## Limitations

- Run counts are stored in a single byte, so long runs are emitted in chunks.
- RLE is useful when input contains repeated consecutive bytes; it can expand data with little repetition.
- The format has no file header, checksum, metadata, or corruption detection.
- An incomplete final byte pair is ignored by the decompressor.

## Project Structure

```text
.
├── compressor.c
└── README.md
```
