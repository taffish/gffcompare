# GffCompare

GffCompare compares transcript annotations against a reference and can combine multiple annotation files into one GTF.

GffCompare is developed by the [GffCompare project](https://github.com/gpertea/gffcompare). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `gffcompare` · `0.12.10-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/gffcompare/0.12.10-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/gffcompare) and [GHCR](https://github.com/taffish/gffcompare/pkgs/container/gffcompare).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**GffCompare 0.12.10** includes two programs. Select `gffcompare` after the launcher to compare or combine transcript annotations, or `trmap` to report overlaps. In this release, `trmap --self -J` can crash on overlaps that lack `gene_name`.

Both programs can truncate inputs when output paths coincide with them. Reading queries from standard input can crash `trmap`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install gffcompare 0.12.10-r1
```

## Quick Start

Place copies of the reference `r.gtf` and grouped query `q.gtf` in a fresh writable directory. Reserve `out` as a new output prefix.

```sh
taf-gffcompare-v0.12.10-r1 -r r.gtf -o out q.gtf
```

Check `out.annotated.gtf` for query IDs, `cmp_ref` and `class_code`, then compare the row counts with `out.stats`.

## Usage

### Install and choose an entry point

Install the exact version from the TAFFISH Index.

```sh
taf install gffcompare 0.12.10-r1
taf-gffcompare-v0.12.10-r1 --version
```

For a local copy, run `taf install --from .` in the project directory.
The short command `taf-gffcompare` follows the selected version. Use the
versioned command to keep this release when several versions are installed.

| Invocation | Result |
| --- | --- |
| `taf-gffcompare --help` | Installed package help |
| `taf-gffcompare --version` | TAFFISH package version |
| `taf-gffcompare -- --help` | Native GffCompare options |
| `taf-gffcompare -- --version` | Native banner, gffcompare v0.12.10 |
| `taf-gffcompare trmap --help` | Native trmap v0.12.9 options. There is no trmap version switch. |
| `taf-gffcompare --compile -r r.gtf q.gtf` | Generated shell text for inspection |

An initial option selects `gffcompare`. A leading program name selects the
program, so use `taf-gffcompare gffcompare q.gtf` for a positional query.
The wrapper separator `--` ends wrapper option processing. Command dispatch
still applies after it.

TAFFISH 0.13.0 joins these arguments as shell text. Ordinary outer quotes
can leave a filename split into words in the generated command. Use simple,
trusted names. For a known file named `q space.gtf`, keep literal quotes
for the second shell parse and inspect the command first.

```sh
taf-gffcompare --compile -r r.gtf -o spaced "'q space.gtf'"
taf-gffcompare -r r.gtf -o spaced "'q space.gtf'"
```

<details>
<summary>Compare or combine files</summary>

Work with copies in a **fresh writable directory**. Keep original files
outside the output area. In the examples, `r.gtf` is the reference,
`q.gtf` and `b.gff3` are grouped query files, and `names` lists one
query path per line. Pick a new output prefix for each run.

```sh
taf-gffcompare gffcompare q.gtf
taf-gffcompare -r r.gtf -o out q.gtf
taf-gffcompare -r r.gtf -p ZED -o many q.gtf b.gff3
taf-gffcompare -i names -o list
printf 'q.gtf\nb.gff3\n' | taf-gffcompare -i - -o frompipe
```

| Mode | What to read back |
| --- | --- |
| Default without a reference | `gffcmp.combined.gtf` and the matching `.stats`, `.tracking` and `.loci` files |
| One query file with a usable reference, default annotation mode | `out.annotated.gtf` retains the query IDs. Check `cmp_ref`, `class_code`, row counts and `out.stats`. |
| Multiple queries or a forced combined mode | `many.combined.gtf`, per-sample fields in `many.tracking`, `many.loci` and `many.stats` |
| Query list or list on stdin | `list.*` or `frompipe.*`. Extra positional queries are ignored with `-i`. Pass a list of paths to `-i -`. A positional `-` can fail the input file check. |

A single query file can also produce combined output with `-D`, `-S`, `-p`,
`-C`, `-A` or `-X`. The containment options can create
`.redundant.gtf`. The optional `-j` output has its own filename.

**Check which records survived.** With one query file and a reference,
`gffcompare -S` alone can switch to combined output and drop a contained
record with the same intron chain and different outer ends. In a test
with intervals 1–120 and 6–115, only the longer record appeared in the
combined GTF, tracking and query map. This also happened with
`-S --strict-match` and with `-D --strict-match`. For comparison, the
same single file in annotation mode with `--strict-match` and no
duplicate filtering retained both IDs. Check the input IDs against the
annotation and maps before using a combined file.

#### Interpret strict matches

Check the original endpoints, the “Matching transcripts” count in
`.stats` and the class codes and map rows separately. For the two-exon
records tested with `gffcompare --strict-match`, the count used `-e`
while the class codes used a one-base tolerance. Moving only the first
endpoint gave these results.

| Shift | Strict mode setting | Matching transcripts | Class in annotation, tracking and query map | Reference map |
| --- | --- | --- | --- | --- |
| 1 base | `-e 0` | 0 | `=` | One mapping |
| 10 bases | Default or `-e 15` | 1 | `~` | Header only |
| 10 bases | `-e 1` | 0 | `~` | Header only |

With strict mode off, the ten-base shift and `-e 1` gave one match and
`=`. In `trmap -T --strict-match`, column two showed `=` for the one-base
shift and `~` for the ten-base shift. An `=` can therefore hide a
difference in endpoints.

#### Map and debug files

GffCompare normally puts `out.q.gtf.tmap` and, with a usable reference,
`out.q.gtf.refmap` **beside the query file**, even with a prefix in a
different directory. A read-only query directory can therefore cause a
late failure after a statistics file was opened. Use `-T` if you do not
need the maps, or copy the queries to a writable directory. List input
and more than six positional queries also suppress maps. Earlier maps
and alternate GTF outputs can survive a rerun. Check newly written files.

With `--debug`, look for `.missed_introns.gff` and `.R_missed.gff`.
Upstream help calls the latter `.R_missed.lst`. The additional
`.Q_discarded.lst` requires `-Q`. A debug or junction file can be empty.

With a positional query file, **`gffcompare --debug -Q -r` can crash**
if even one reference sequence has no query records. This happened both
with no shared sequence and with a shared sequence plus one extra
reference sequence. Exit 139 left empty statistics, maps and debug files.
`-T` suppressed the maps but the crash still left empty statistics and
debug files. Discard the failed results. Keep the inputs and `-Q`, omit
`--debug` and rerun in a fresh directory. Both tests then completed with
the original reference counts. Adding `-R` limits the reference set to
overlaps. Removing `-Q` changes the query set.

#### Optional user-supplied files

```sh
taf-gffcompare -s seq.fa -r r.gtf -T -o named q.gtf
```

Supply your own local FASTA only when needed. This command can create
`seq.fa.fai`. It can reuse an adjacent index, look for the basename in the
working directory or write the index there if the source directory is
read-only. Use a clean directory and a matching, current index. A directory
of individual files can also be passed to `-s`. The lookup tries the
sequence name, then the `.fa` and `.fasta` suffixes. Check the names and
read warnings. A missing sequence can produce a warning and exit 0.

Without `-r`, `gffcompare -s sequences` failed in a test with a matching
`sequences/unit.fa` file, both with one line of sequence and with wrapped
lines. It reported `improper genomic coordinate` and exited 1, leaving
empty `.combined.gtf`, `.tracking` and `.loci` files, partial statistics
and a header-only `.tmap`. A directory worked in a separate test with
a matching reference and `-p TCONS`. Discard failed results and try a
fresh directory with the FASTA file named directly. Changing only the
argument to `-s sequences/unit.fa` worked for both layouts and created
`sequences/unit.fa.fai`. Verify the index against the file and check the
new outputs.

No database, model, remote lookup or automatic data download is needed.
Keep inputs inside the mounted working directory or explicitly bind an
external directory read-only at the path you pass to the program.

</details>

### List overlaps with trmap

Use grouped GFF/GTF records with exons directly after the parent record,
or BED files named with the `.bed` suffix. Use a **named query file**.

```sh
taf-gffcompare trmap r.gtf q.gtf
taf-gffcompare trmap -T r.gtf q.gtf
taf-gffcompare trmap -S r.gtf q.gtf
taf-gffcompare trmap -o details -t matches.tsv r.gtf q.gtf
```

The default writes a detailed report to stdout. `-T` writes a seven-field
table and `-S` prints overlap percentages. Choose at most one of `-T`,
`-J` and `-S`. Use `-t` to write a second table, with `-B` or
`--best` if desired. With `-T -t` the table goes to `-t` and `-o`
can be empty. Use distinct paths. For self-comparison, `trmap --self`
takes exactly **one named file** and skips identical IDs. Passing no file
or passing two files is invalid and can crash the program. Discard failed
results and rerun with one file.

### TAFFISH help

```sh
taf-gffcompare-v0.12.10-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/gffcompare/0.12.10-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Use grouped GTF or GFF3 records and an output prefix without an extension. The prefix identifies the GTF, statistics, tracking and loci files. When generated, `.tmap` and `.refmap` files go beside the query files.

## Technical Details

Release: [v0.12.10-r1](https://github.com/taffish/gffcompare/tree/v0.12.10-r1) · [Package manifest](https://github.com/taffish/gffcompare/blob/564ff15a78085fded73486516b4f920952caf443/taffish.toml) · Image: `ghcr.io/taffish/gffcompare:0.12.10-r1`

<details>
<summary>Package overview</summary>

Use `taf-gffcompare` to compare annotation files with a reference, combine
several files, or report overlaps with `trmap`. Both programs run from
the same [GffCompare v0.12.10 release](https://github.com/gpertea/gffcompare/releases/tag/v0.12.10).
This package adds a TAFFISH launcher and a Linux image. It preserves the
upstream programs, including the limitations below.

</details>

<details>
<summary>Containers and validation</summary>

Use a locally available image or the
versioned image `ghcr.io/taffish/gffcompare:0.12.10-r1`. Select one
installed backend as needed.

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-gffcompare -- --version
TAFFISH_CONTAINER_BACKEND=podman taf-gffcompare -- --version
TAFFISH_CONTAINER_BACKEND=apptainer taf-gffcompare -- --version
```

On Linux with rootful Docker, set
`TAFFISH_DOCKER_RUN_ARGS="--user $(id -u):$(id -g)"` to write as your
host account. Use a writable working directory on every backend. For an
offline Apptainer run, make the matching SIF available as
`ghcr.io_taffish_gffcompare_0.12.10-r1.sif` in the configured TAFFISH
`images/sif` directory.

| Native Linux image | Backends checked with the local candidate |
| --- | --- |
| amd64 | Docker, rootless Podman and an unprivileged Apptainer run with a read-only SIF |
| arm64 | Docker Desktop and rootless Podman on Apple silicon |

The checks use artificial format records, exact offline smoke commands,
ordinary-user permission tests and mounted output readback. They cover
command behavior and packaging. They do not assess biological accuracy
or production scale.

</details>

## Troubleshooting

### Check for upstream failures

| Condition | Observed effect and safer practice |
| --- | --- |
| `trmap` with query `-` | A valid input stream can crash the program. Save the query to a named file first and discard failed output. |
| `trmap -J` | Five tab-separated fields were observed. The gene-count field advertised in help is absent. Parse the five fields as query ID, location, overlaps, gene list and junctions. Verify field counts and IDs. |
| `trmap -J` on a sequence absent from the reference | The query can disappear with exit 0. Check sequence coverage and reconcile the reported IDs with the query file. |
| `trmap --self -J` with overlapping records lacking gene names | This can crash. Avoid that combination or use a copy with verified `gene_name` attributes on all records. |
| Empty inputs | Both programs can exit 0. An empty reference can switch GffCompare to combined output. Check parsed record counts, output names and IDs. |
| Malformed query lines | `gffcompare` and `trmap -T` can silently skip a bad line among valid records or exit 0 with no usable records. A file containing only `bad_record` left empty combined and tracking files and `nan` in GffCompare statistics. The trmap table was empty. Check format and grouping first, then reconcile counts and IDs. Correct the input copy and rerun in a clean directory. |
| Reused names, missing inputs or output errors | Both programs can truncate files before completion, including inputs on path collisions. A dotted GffCompare `-o` value can be used directly as the statistics filename. Use an extension-free prefix and keep all input, `-j`, `-o` and `-t` paths distinct. |
| Full output device | Both programs can lose writes without a diagnostic and exit 0. This affected GffCompare statistics or combined GTF and trmap `-o` or `-t` output. Statistics even claimed one record written when the combined file could not receive it. Check space in advance, read back each file and verify counts and IDs. Rerun from intact copies in a fresh directory with sufficient space. |

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Source and licenses

The [Dockerfile](docker/Dockerfile) builds `make release` directly from
the [standalone source archive](https://github.com/gpertea/gffcompare/releases/download/v0.12.10/gffcompare-0.12.10.tar.gz)
at [commit 8f1bca3](https://github.com/gpertea/gffcompare/commit/8f1bca369cdbf8d4a3beca8eea19ef55986f67de).
Its SHA-256 is `509ee6604e68b7c7c87e7680b2abb77ac39b3a474cef936e08eedb9e1ffe8e3a`.
The archive includes gclib. The upstream trmap source retains the 0.12.9
banner. The package installs the two released executables. Repository-only
Perl utilities and upstream test data are outside the distribution.

The TAFFISH packaging uses [Apache-2.0](LICENSE). GffCompare and its
bundled gclib are distributed under the upstream MIT license. Included
headers carry additional notices for khashl (MIT), xxHash (BSD-2-Clause)
and wyhash (Unlicense). See `/usr/local/share/doc/gffcompare/` in the
image for those notices and the original license and README. Debian
runtime package notices remain in `/usr/share/doc/`.

Cite Pertea G and Pertea M, [GFF Utilities: GffRead and GffCompare](https://doi.org/10.12688/f1000research.23297.2),
F1000Research 9, 304 (2020), [PMID 32489650](https://pubmed.ncbi.nlm.nih.gov/32489650/).
The [upstream README](https://github.com/gpertea/gffcompare/blob/v0.12.10/README.md)
links the first article version.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
