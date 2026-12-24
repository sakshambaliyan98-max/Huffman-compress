# Huffman compressor

This directory contains the C++17 source, Makefile and sample input. See the [project guide](../README.md) for the archive format, algorithm walkthrough and CLI reference.

From this directory, run the sample compression and decompression check.

```bash
mkdir -p output
make
make run-test
```

The final comparison should print `PASS: files are identical`. Run `make clean` to remove the binary, object files and sample outputs.
