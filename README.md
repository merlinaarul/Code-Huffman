## Huffman Coding

An academic C project implementing lossless file compression and decompression using Huffman coding. The project explores binary trees, linked lists, frequency analysis, bitwise operations and binary file I/O.

### Files

| File | Description |
| --- | --- |
| `compresser.c` | Builds the Huffman tree, generates the encoding table and writes a compressed file. |
| `decompresser.c` | Reads the encoding table, reconstructs the tree and decodes the compressed bitstream. |

### How it works

1. Count the occurrences of each byte in the input file.
2. Build the Huffman tree by repeatedly combining the two lowest-frequency nodes.
3. Assign binary prefix codes by traversing the tree.
4. Write the code table and total number of encoded bits in a file header, followed by the packed bitstream.
5. Reconstruct the tree during decompression and recover the original bytes.

### Build and run

Requires a C compiler such as GCC. Compile each program separately:

```bash
gcc -std=c11 compresser.c -o compresser
gcc -std=c11 decompresser.c -o decompresser
```

Compress a file and recover its contents:

```bash
./compresser input.txt compressed.huf
./decompresser compressed.huf restored.txt
cmp input.txt restored.txt
```

On Linux/macOS, a successful `cmp` produces no output when the files are identical.

### Example results

Local round-trip checks of the original implementation:

| Input | Original size | Compressed size | Restored |
| --- | ---: | ---: | --- |
| Repeated text | 2,600 bytes | 872 bytes | Yes |
| Repeated binary pattern | 800 bytes | 229 bytes | Yes |

Compression efficiency depends on the input's symbol distribution and the size of the header.

### Known limitations

This is an academic implementation. Files containing a single distinct byte or all 256 possible byte values did not round-trip correctly in local tests. Input argument checking, malformed-file handling and support for very large files could also be improved. The current binary format uses fixed-width fields and native byte order.
