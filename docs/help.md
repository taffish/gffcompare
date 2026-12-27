GffCompare 0.12.10-r1
Compare annotation files, combine records or list reference overlaps.
Usage:
  taf-gffcompare --help                    Installed wrapper help
  taf-gffcompare --version                 Package version
  taf-gffcompare -- --help                 Native gffcompare options
  taf-gffcompare -- --version              Native gffcompare v0.12.10
  taf-gffcompare trmap --help              Bundled trmap v0.12.9
  taf-gffcompare --compile -r r.gtf q.gtf  Show the shell command only
An initial option selects gffcompare. Name the program before a filename
or a trmap option. A leading -- ends wrapper options and keeps dispatch.
This release's trmap has no --version switch. Check its help banner.
TAFFISH 0.13.0 joins arguments as shell text. Outer quotes alone can lose
spaces. Use simple trusted paths without shell metacharacters. For a file
named q space.gtf, keep inner quotes and check the command first.
  taf-gffcompare --compile -r r.gtf -o spaced "'q space.gtf'"
  taf-gffcompare -r r.gtf -o spaced "'q space.gtf'"

Examples:
Work in a new writable directory with copies of grouped GTF or GFF3 files.
Here r.gtf is the reference and q.gtf and b.gff3 are queries.
  taf-gffcompare gffcompare q.gtf
  taf-gffcompare -r r.gtf -o out q.gtf
  taf-gffcompare -r r.gtf -p ZED -o many q.gtf b.gff3
  taf-gffcompare -i names -o list
  printf 'q.gtf\nb.gff3\n' | taf-gffcompare -i - -o frompipe
Look for gffcmp.combined.gtf, out.annotated.gtf or many.combined.gtf,
plus .stats, .tracking and .loci. Use named annotation files. With -i,
list one path per line in names or on stdin. Extra queries are ignored.
Per-query .tmap and reference .refmap files go beside the queries. Use
-T to skip them. Lists and over six positional queries also suppress maps.
Old maps can remain. With --debug look for .R_missed.gff despite the
help's .lst suffix. .Q_discarded.lst needs -Q. Debug files can be empty.

  taf-gffcompare trmap r.gtf q.gtf
  taf-gffcompare trmap -T r.gtf q.gtf
  taf-gffcompare trmap -S r.gtf q.gtf
  taf-gffcompare trmap -o details -t matches.tsv r.gtf q.gtf
trmap reads grouped records or .bed files. Keep exons together directly
after their parent. The default report goes to stdout. -T prints seven
fields. -S prints overlap percentages. Use -t for a second table with the
default report. With -T -t the table goes to -t and -o can be empty.

Check upstream results
- With --strict-match, check endpoints, class codes, map rows and match
  counts separately. In gffcompare, -e 0 gave zero matches but code = for
  a one-base shift. With -e 15 a ten-base shift gave one match but code ~.
  trmap -T --strict-match also gave = for the one-base shift.
- gffcompare -S can force combined output and drop a contained query
  with the same intron chain but different ends even with --strict-match.
  Check IDs against default annotation with one query file and a reference.
- With a positional query, gffcompare --debug -Q -r can crash if even one
  reference sequence has no query records. Exit 139 left empty stats, maps
  and debug files. With -T the crash still left empty stats and debug files.
  Discard failed output. Keep -Q and rerun in a fresh directory without
  --debug. Adding -R changes the reference scope.
- trmap can crash with query - even on valid stdin. Use a named file.
- trmap --self takes exactly one named file. Zero or two can cause a crash.
  trmap --self -J can crash on overlaps without gene_name. Avoid this
  combination or supply verified names on a copy. Discard failed output.
- trmap -J emits five tab-separated fields, omitting the advertised gene
  count. A query on a sequence absent from the reference can disappear
  with exit 0. Check field counts and IDs against the inputs.
- Both tools can silently skip bad lines and exit 0 with no usable records.
  Empty files can pass. An empty reference can cause combined gffcompare
  output. Check format and grouping first, then verify files, counts and IDs.
- Both can truncate files, even inputs, on path collisions or leave partial
  output. Keep -j, -t and -o distinct. Use a fresh extension-free gffcompare
  -o prefix. A dotted name can become the statistics file.
- On a full device both can silently lose output with exit 0. Even stats
  can report a successful write. Check space and read back every file.
  Retry from intact copies in a clean directory with enough space.

Optional local files
  taf-gffcompare -s seq.fa -r r.gtf -T -o named q.gtf
  Supply local FASTA. No download occurs. Check warnings and names on exit 0.
  The .fai can be read or written beside it or in the working directory.
  Avoid stale indexes. Use the mounted directory or a read-only bind.
  Without -r, gffcompare -s with a directory can exit 1 reporting
  "improper genomic coordinate". Discard empty .combined.gtf, .tracking and
  .loci files and partial stats and maps. Retry in a fresh directory with -s
  naming the file. Check its .fai. Directory mode worked with a matching -r.

Backend selection
  TAFFISH_CONTAINER_BACKEND=docker taf-gffcompare -- --version
  TAFFISH_CONTAINER_BACKEND=podman taf-gffcompare -- --version
  TAFFISH_CONTAINER_BACKEND=apptainer taf-gffcompare -- --version
  Docker and Podman use Linux amd64 or arm64. Apptainer uses Linux amd64.
  With rootful Docker, set TAFFISH_DOCKER_RUN_ARGS to
  "--user $(id -u):$(id -g)" for host-owned output on Linux.
