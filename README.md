# The Zip file is a quine
loop.zip -> loop.7z -> loop.rar -> loop.zip.gz -> loop.zip

It uses a different Compression algo for each file.

| Layer | Archive | Compression Algorithm | Method ID | Archive Size | Extracted Size |
|------:|---------|-----------------------|-----------|-------------:|---------------:|
| 1 | `loop.zip` | Zstandard (ZSTD) | `93` | 968 B | 1,015 B |
| 2 | `loop.7z` | LZMA2 | `0x21` | 1,015 B | 1,452 B |
| 3 | `loop.rar` | RAR5 (Normal) | `3` | 1,452 B | 1,828 B |
| 4 | `loop.zip.gz` | DEFLATE | `8` | 1,828 B | 968 B |
