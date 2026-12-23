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

Measured on 2026-12-23 on Linux x86-64 with an AMD Ryzen 7 PRO 6850U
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
| `seqtk seq` | 1.164 | 245.52 |
| `seqkit seq -w 0` | 1.126 | 478.61 |
| `fastx-tools seq` | **1.115** | 246.55 |
| `fastx-tools seq-needletail` | 2.020 | 512.32 |

Human T2T genome with single-line sequences (`t.human.single-line.fna`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 1.140 | 245.31 |
| `seqkit seq -w 0` | **1.085** | 472.98 |
| `fastx-tools seq` | 1.123 | 246.30 |
| `fastx-tools seq-needletail` | 1.392 | 249.32 |

Five million single-end 150 bp reads (`t.fq`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 1.254 | 8.43 |
| `seqkit seq -w 0` | 0.828 | 36.11 |
| `fastx-tools seq` | **0.615** | 9.37 |
| `fastx-tools seq-needletail` | 0.644 | 9.06 |

### Compressed FASTA/Q input and plain output

Gzip-compressed human T2T genome (`t.human.fna.gz`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 8.756 | 245.38 |
| `seqkit seq -w 0` | 10.536 | 482.09 |
| `fastx-tools seq` | **4.439** | 246.37 |
| `fastx-tools seq-needletail` | 6.146 | 504.46 |

Gzip-compressed single-end reads (`t.fq.gz`).

| Command | Elapsed (s) | Peak RSS (MiB) |
| --- | ---: | ---: |
| `seqtk seq` | 4.501 | 8.45 |
| `seqkit seq -w 0` | 4.339 | 37.18 |
| `fastx-tools seq` | **1.876** | 9.52 |
| `fastx-tools seq-needletail` | 1.953 | 9.47 |

### Gzip input and compressed output

All four commands read `t.fq.gz`. Output files were written to a scratch directory.
SeqKit writes BGZF for the `.gz` suffix and uses level 5 by default.
The other commands in this table write ordinary gzip. The elapsed time includes
the entire pipeline for seqtk. All output files from both runs decompressed to
the same FASTQ bytes as the input.

| Command | Format | Elapsed (s) | Peak RSS (MiB) | Output size (MiB) |
| --- | --- | ---: | ---: | ---: |
| `seqtk seq t.fq.gz \| pigz -c > t.seqtk.gz` | gzip | 14.723 | 20.62 | 313.90 |
| `seqkit seq -w 0 t.fq.gz -o t.seqkit.gz` | BGZF | 4.921 | 35.64 | 346.36 |
| `fastx-tools seq t.fq.gz -o t.fastx.gz` | gzip | 4.662 | 13.84 | 315.34 |
| `fastx-tools seq-needletail t.fq.gz -o t.needletail.gz` | gzip | **4.598** | 13.62 | 315.34 |

## License

[MIT License](https://github.com/shenwei356/fastx-tools/blob/master/LICENSE)
