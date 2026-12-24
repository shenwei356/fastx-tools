# fastx-tools

fastx-tools is a toolkit for FASTA/Q file manipulation, for learning purposes.
It uses [fastseq](https://github.com/shenwei356/fastseq) for FASTA/Q file parsing.

## Build

`cargo build --release --locked` enables the statically linked libdeflate
BGZF encoder for Linux x86-64 (GNU and musl), Linux ARM64 (GNU), and macOS
Apple Silicon. These targets need a C compiler for the target. Users of the
resulting binary do not need to install libdeflate.

Windows MSVC and other targets use zlib-rs by default. To opt into libdeflate
on another target, pass `--features libdeflater` and use a compatible C
toolchain. Ordinary gzip uses zlib-rs on all targets.

## Benchmarking

Measured on 2026-12-24 on Linux x86-64 with an AMD Ryzen 7 PRO 6850U
(16 logical CPUs). All three tools were run from `/usr/local/bin`.

- [seqtk](https://github.com/lh3/seqtk) 1.5-r133
- [SeqKit](https://github.com/shenwei356/seqkit/) 2.15.0
- fastx-tools 0.1.4 with [fastseq](https://github.com/shenwei356/fastseq) 0.2.0 and [Needletail](https://github.com/onecodex/needletail) 0.7.4
- pigz 2.8 for the seqtk compressed-output pipeline

Each command ran once under Hyperfine 2.0.0 for elapsed time and once
separately under [memusg](https://github.com/shenwei356/memusg) for peak RSS.
The input was read into the page cache before each run. The memory run sampled
total RSS across the command and its subprocesses every 20 ms, including both
seqtk and pigz for the compression pipeline. Tools used their default settings
apart from `seqkit seq -w 0`, which disables FASTA line wrapping. These are
single-run measurements.

For plain output, the benchmark commands can be reproduced with the following
example. For memory, use each of the same commands under `memusg`.

```sh
in=t.human.fna
hyperfine --runs 1 --shell "bash -o pipefail" --prepare "cat -- \"$in\" > /dev/null" \
    "seqtk seq \"$in\" > /dev/null" \
    "seqkit seq -w 0 \"$in\" > /dev/null" \
    "fastx-tools seq \"$in\" > /dev/null" \
    "fastx-tools seq-needletail \"$in\" > /dev/null"
cat -- "$in" > /dev/null
memusg -H -p 0.02 bash -o pipefail -c 'fastx-tools seq "$1" > /dev/null' bash "$in"
```

### Plain FASTA/Q input and plain output

Human T2T genome with multiple-line sequences (`t.human.fna`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 3.467 | 245.25 |
| `seqkit seq -w 0` | 3.408 | 477.85 |
| `fastx-tools seq` | **1.260** | 246.21 |
| `fastx-tools seq-needletail` | 3.382 | 509.83 |

Human T2T genome with single-line sequences (`t.human.single-line.fna`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 1.767 | 245.27 |
| `seqkit seq -w 0` | **1.028** | 475.68 |
| `fastx-tools seq` | 1.058 | 246.06 |
| `fastx-tools seq-needletail` | 1.382 | 249.30 |

Five million single-end 150 bp reads (`t.fq`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 1.244 | 8.29 |
| `seqkit seq -w 0` | 0.752 | 30.32 |
| `fastx-tools seq` | **0.568** | 9.21 |
| `fastx-tools seq-needletail` | 0.596 | 9.21 |

### Compressed FASTA/Q input and plain output

Gzip-compressed human T2T genome (`t.human.fna.gz`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 8.880 | 245.36 |
| `seqkit seq -w 0` | 4.976 | 481.11 |
| `fastx-tools seq` | **4.576** | 246.36 |
| `fastx-tools seq-needletail` | 6.238 | 509.93 |

Gzip-compressed single-end reads (`t.fq.gz`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 4.509 | 8.42 |
| `seqkit seq -w 0` | **1.793** | 36.88 |
| `fastx-tools seq` | 1.858 | 9.53 |
| `fastx-tools seq-needletail` | 1.898 | 9.37 |

### Gzip input and compressed output

All four commands read `t.fq.gz`. Output files were written to a scratch directory.
SeqKit writes BGZF for the `.gz` suffix and uses level 5 by default.
The other commands in this table write ordinary gzip. The elapsed time includes
the entire pipeline for seqtk. All output files from both runs decompressed to
the same FASTQ bytes as the input.

| Command | Format | Elapsed (s) | Peak RSS (MiB) | Output size (MiB) |
| --- | --- | ---: | ---: | ---: |
| `seqtk seq t.fq.gz \| pigz -c > t.seqtk.gz` | gzip | 14.572 | 20.65 | 313.90 |
| `seqkit seq -w 0 t.fq.gz -o t.seqkit.gz` | BGZF | **3.745** | 36.60 | 346.36 |
| `fastx-tools seq t.fq.gz -o t.fastx.gz` | gzip | 4.779 | 13.79 | 315.34 |
| `fastx-tools seq-needletail t.fq.gz -o t.needletail.gz` | gzip | 4.854 | 13.78 | 315.34 |

## License

[MIT License](https://github.com/shenwei356/fastx-tools/blob/master/LICENSE)
