# R3-curation-pilot

Assembly curation pilot for 20 HPRC R3 samples, comparing three assembly strategies: raw verkko assemblies, TTT-patched (panpatch v1), and reference-patched (panpatch v2-ref). 18 of the 20 samples have panpatch assemblies; HG00272 and HG00329 have R3 raw only.

## Samples

| Path | Description |
|---|---|
| `sample/pilot20_samples.csv` | Sample list with sex and population (20 samples) |

## Assemblies

Three assembly types are evaluated in this pilot.

### r3_raw

Verkko v2.3.2 hybrid assemblies (HiFi + ONT UL + Hi-C phasing), identical to the main R3 release.

Assemblies are deposited to s3 under the submission prefix: [R3_verkko-v2.3.2_hybrid_assembly](https://s3-us-west-2.amazonaws.com/human-pangenomics/index.html?prefix=submissions/bed38f3f-cac4-4703-9852-181bc362cea1--R3_verkko-v2.3.2_hybrid_assembly/)

| Path | Description |
|---|---|
| `assemblies/r3_raw_assembly_index.csv` | Haplotype FASTA paths on s3 (20 samples) |

### panpatch_ttt

Panpatch v1 assemblies: low-quality and unresolved regions in the r3_raw assembly are patched using T2T-CHM13v2 as the patch source.

Assemblies are deposited to s3 under the submission prefix: [panpatch-pilot-v1](https://s3-us-west-2.amazonaws.com/human-pangenomics/index.html?prefix=submissions/8b47ec5e-9653-11f1-8a5c-e76d6dc4bd3d--panpatch-pilot-v1/pilot-v1-ttt/patches-v2/)

| Path | Description |
|---|---|
| `assemblies/panpatch_ttt_assembly_index.csv` | Haplotype FASTA paths on s3 (18 samples) |

### panpatch_v2ref

Panpatch v2 assemblies: same patching approach but using the pangenome reference graph as the patch source instead of T2T-CHM13v2.

Assemblies are deposited to s3 under the submission prefix: [panpatch-pilot-v1 (v2-ref)](https://s3-us-west-2.amazonaws.com/human-pangenomics/index.html?prefix=submissions/8b47ec5e-9653-11f1-8a5c-e76d6dc4bd3d--panpatch-pilot-v1/pilot-v1-ttt-ref/patches-v2-ref/)

| Path | Description |
|---|---|
| `assemblies/panpatch_v2ref_assembly_index.csv` | Haplotype FASTA paths on s3 (18 samples) |

## Assembly QC

Each assembly type was evaluated with the same QC pipeline, covering:

- **CenSat** — centromere and satellite annotation
- **Compleasm** — BUSCO-based gene completeness (primates lineage)
- **Flagger** — HiFi and ONT R10 alignment-based error / duplication / collapse flagging
- **NucFlag** — coverage-based misassembly detection (not yet run for panpatch_ttt)

> Flagger BAMs preserve base modification tags (MM/ML). The pipeline uses `samtools fastq -TMM,ML,Mm,Ml` + `minimap2 -y`, so methylation calls from the original uBAMs are retained.

| Path | Description |
|---|---|
| `assembly_qc/pilot20_comparison.csv` | Combined QC metrics for all 3 assembly types (56 rows) |
| `assembly_qc/r3_raw_qc_summary.csv` | Haplotype-level QC for r3_raw |
| `assembly_qc/r3_raw_sample_summary.csv` | Sample-level QC for r3_raw |
| `assembly_qc/panpatch_ttt_qc_summary.csv` | Haplotype-level QC for panpatch_ttt |
| `assembly_qc/panpatch_ttt_sample_summary.csv` | Sample-level QC for panpatch_ttt |
| `assembly_qc/panpatch_v2ref_qc_summary.csv` | Haplotype-level QC for panpatch_v2ref |
| `assembly_qc/panpatch_v2ref_sample_summary.csv` | Sample-level QC for panpatch_v2ref |

QC results on s3:

| Assembly type | SSDS submission |
|---|---|
| r3_raw | [R3_verkko-v2.3.2_TTT_qc_pilot](https://s3-us-west-2.amazonaws.com/human-pangenomics/index.html?prefix=submissions/4609cf7a-82af-432c-af14-9477dfbb9972--R3_verkko-v2.3.2_TTT_qc_pilot/) |
| panpatch_v2ref | [panpatch_pilot_v2_ref_qc](https://s3-us-west-2.amazonaws.com/human-pangenomics/index.html?prefix=submissions/73CFC2A4-A5A4-4605-ABBD-6A36D4B785B7--panpatch_pilot_v2_ref_qc/) |
| panpatch_ttt | not yet uploaded |
