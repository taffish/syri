taf-syri

TAFFISH wrapper for SyRI 1.8.2, the Synteny and Rearrangement
Identifier for whole-genome assembly alignments.

Usage:
  taf-syri --help
  taf-syri --version
  taf-syri --compile [ARGS...]
  taf-syri -- [SYRI_ARGS...]
  taf-syri [SYRI_OPTION_ARGS...]
  taf-syri syri [SYRI_ARGS...]
  taf-syri chroder [CHRODER_ARGS...]
  taf-syri minimap2 [ARGS...]
  taf-syri nucmer [ARGS...]
  taf-syri samtools [ARGS...]

Wrapper options:
  --help       Show this TAFFISH app help
  --version    Show TAFFISH package version
  --compile    Print generated shell code instead of running it
  --           Stop wrapper option parsing and pass following args to syri

Default command:
  syri

Minimal table-input example:
  taf-syri syri \
    -c alignments.tsv \
    -F T \
    --nosnp \
    --nosv \
    --novcf \
    -k \
    --prefix sample.

PAF input example:
  taf-syri minimap2 -cx asm5 --eqx ref.fa qry.fa > alignments.paf
  taf-syri syri \
    -c alignments.paf \
    -F P \
    --cigar \
    -r ref.fa \
    -q qry.fa \
    --prefix sample.

MUMmer-style example:
  taf-syri nucmer --maxmatch -c 100 -b 500 -l 50 ref.fa qry.fa
  taf-syri syri \
    -c out.filtered.coords \
    -d out.filtered.delta \
    -r ref.fa \
    -q qry.fa \
    --prefix sample.

Chroder example:
  taf-syri chroder alignments.tsv ref.fa qry.fa -F T -o pseudochrom

Notes:
  SyRI accepts table (-F T), SAM (-F S), BAM (-F B), and PAF (-F P)
  alignment inputs. For minimap2 SAM/PAF workflows, use --eqx and pass
  --cigar to syri when the CIGAR string should be used for SNP/indel
  detection.

  The image includes syri, chroder, show-snps/nucmer from MUMmer, minimap2,
  samtools, Python, NumPy, pandas, SciPy, psutil, igraph, pysam, and
  longestrunsubsequence.

  Because command_mode is enabled, a first non-option argument is treated as
  an executable in the SyRI container. Prefer taf-syri syri ... for explicit
  upstream SyRI calls and taf-syri chroder ... for the helper command.

Boundaries:
  Reference genomes, query assemblies, prepared whole-genome alignments,
  plotsr, Nextflow pipelines, and downstream plotting/reporting workflows are
  not bundled as SyRI app data or workflows. The supported upstream command
  surface is syri and chroder; auxiliary source scripts that upstream does not
  install as console entry points are copied for provenance but are not stable
  TAFFISH commands.

  Large genomes can require substantial memory and runtime. Smoke tests use
  only tiny synthetic coordinate fixtures and do not validate biological
  correctness on real assemblies.

Upstream:
  Source: https://github.com/schneebergerlab/syri
  Docs: https://schneebergerlab.github.io/syri/
  Version: 1.8.2
  License: MIT
  Citation: Goel et al. 2019, DOI 10.1186/s13059-019-1911-0
