# Pin the Debian 12 slim multi-platform index in both stages. Refresh both
# references together only after checking the amd64 and arm64 manifests.
FROM debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c AS build

# Build-only packages follow signed bookworm updates. If a mirror is down,
# retry the signed suite or restore the matching Debian snapshot.
RUN apt-get -o Acquire::Retries=3 update \
 && DEBIAN_FRONTEND=noninteractive apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
      ca-certificates curl g++ make \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /build
# Use the standalone release with its own gclib. On download failure,
# retry the release or restore identical bytes. Never bypass the checksum.
RUN curl -fsSL --proto '=https' --retry 3 --connect-timeout 20 --max-time 120 \
      https://github.com/gpertea/gffcompare/releases/download/v0.12.10/gffcompare-0.12.10.tar.gz \
      -o source.tar.gz \
 && echo '509ee6604e68b7c7c87e7680b2abb77ac39b3a474cef936e08eedb9e1ffe8e3a  source.tar.gz' | sha256sum -c - \
 && tar -xzf source.tar.gz --strip-components=1 \
 && test -s gclib/gff.cpp \
 && make -j2 release \
 && install -d -m 0755 /out/bin /out/share/doc/gffcompare \
 && install -s -m 0755 gffcompare trmap /out/bin/ \
 && install -m 0644 LICENSE README.md /out/share/doc/gffcompare/ \
 && sed -n '1,20p' gclib/khashl.hh > /out/share/doc/gffcompare/khashl.txt \
 && sed -n '1,34p' gclib/xxhash.h > /out/share/doc/gffcompare/xxhash.txt \
 && sed -n '1,3p;241,$p' gclib/wyhash.h > /out/share/doc/gffcompare/wyhash.txt \
 && chmod 0644 /out/share/doc/gffcompare/*.txt

FROM debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c

COPY --from=build /out/ /usr/local/
ENV TAFFISH_ENV=TAFFISH TAFFISH_NAME=gffcompare
# trmap reports 0.12.9 in this release and has no version switch.
RUN set -eu; \
    test "$(gffcompare --version 2>&1)" = 'gffcompare v0.12.10'; \
    trmap -h 2>&1 | grep -F 'trmap v0.12.9'; \
    cd "$(mktemp -d)"; \
    printf 'unit0\ttoy\texon\t1\t50\t.\t+\t.\tgene_id "g"; transcript_id "t1";\n' > a.gtf; \
    gffcompare -T -r a.gtf a.gtf; \
    grep -F 'transcript_id "t1"' gffcmp.annotated.gtf; \
    trmap -S a.gtf a.gtf > hits; \
    grep -F 't1:' hits; \
    rm -f a.gtf hits gffcmp.*
