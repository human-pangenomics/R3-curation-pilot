# R3-curation-pilot

Assembly curation pilot for 20 HPRC R3 samples, comparing three assembly strategies:
raw verkko assemblies, TTT-patched (panpatch v1), and reference-patched (panpatch v2-ref).

## Samples

20 pilot samples from the R3 HPRC cohort. 18 of the 20 have panpatch assemblies; HG00272 and HG00329 have R3 raw assemblies only.

| Sample | Panpatch |
|---|---|
| HG00097 | yes |
| HG00099 | yes |
| HG00126 | yes |
| HG00128 | yes |
| HG00133 | yes |
| HG00140 | yes |
| HG00146 | yes |
| HG00232 | yes |
| HG00235 | yes |
| HG00253 | yes |
| HG00272 | no |
| HG00280 | yes |
| HG00290 | yes |
| HG00320 | yes |
| HG00321 | yes |
| HG00323 | yes |
| HG00329 | no |
| HG00344 | yes |
| HG00350 | yes |
| HG01074 | yes |

## Assembly Types

### r3_raw
Verkko v2.3.2 hybrid assemblies (HiFi + ONT UL + Hi-C phasing), identical to the main R3 release.

**Assemblies (S3):**
```
s3://human-pangenomics/submissions/bed38f3f-cac4-4703-9852-181bc362cea1--R3_verkko-v2.3.2_hybrid_assembly/{SAMPLE}/assemblies/
```

### panpatch_ttt
Panpatch v1 assemblies patched against the T2T-CHM13v2 reference. Patches low-quality and missing regions in the R3 raw assembly using a reference-guided approach.

**Assemblies (S3):**
```
s3://human-pangenomics/submissions/8b47ec5e-9653-11f1-8a5c-e76d6dc4bd3d--panpatch-pilot-v1/pilot-v1-ttt/patches-v2/{SAMPLE}.hap{1,2}.fa.gz
```

### panpatch_v2ref
Panpatch v2 assemblies patched against the latest pangenome reference graph. An evolution of the TTT-patching approach using the pangenome graph as the patch source.

**Assemblies (S3):**
```
s3://human-pangenomics/submissions/8b47ec5e-9653-11f1-8a5c-e76d6dc4bd3d--panpatch-pilot-v1/pilot-v1-ttt-ref/patches-v2-ref/{SAMPLE}.hap{1,2}.fa.gz
```

## QC

Each assembly type was evaluated with the same QC pipeline. All QC outputs are located on the per-assembly-type SSDS submissions listed below.

### Tools

| Tool | Description | HiFi | ONT R10 |
|---|---|---|---|
| Compleasm | BUSCO-based gene completeness (primates lineage) | — | — |
| CenSat | Centromere and satellite annotation (RepeatMasker + ref-oriented) | — | — |
| Flagger | Coverage-based error / duplication / collapse flagging | ✓ | ✓ |
| NucFlag | k-mer-based misassembly detection | ✓ | ✓ |
| Yak QV | k-mer quality value vs Hi-C reads | — | — |
| Quaak | CHM13v2 unique k-mer presence | — | — |

> **Note:** Flagger BAMs preserve base modification tags (MM/ML). The pipeline uses `samtools fastq -TMM,ML,Mm,Ml` + `minimap2 -y`, so methylation calls from the original HiFi/ONT uBAMs are retained in the aligned BAMs.

> **Note:** NucFlag has not yet been run for `panpatch_ttt`.

### QC output files

| File | Description |
|---|---|
| `qc/pilot20_comparison.csv` | Combined QC metrics for all 3 assembly types (56 rows = 20 r3_raw + 18 panpatch_ttt + 18 panpatch_v2ref) |
| `qc/r3_raw_qc_summary.csv` | Haplotype-level QC for r3_raw (40 rows) |
| `qc/r3_raw_sample_summary.csv` | Sample-level QC for r3_raw (20 rows) |
| `qc/panpatch_ttt_qc_summary.csv` | Haplotype-level QC for panpatch_ttt (36 rows) |
| `qc/panpatch_ttt_sample_summary.csv` | Sample-level QC for panpatch_ttt (18 rows) |
| `qc/panpatch_v2ref_qc_summary.csv` | Haplotype-level QC for panpatch_v2ref (36 rows) |
| `qc/panpatch_v2ref_sample_summary.csv` | Sample-level QC for panpatch_v2ref (18 rows) |

### QC outputs on S3

| Assembly type | SSDS submission | S3 prefix |
|---|---|---|
| r3_raw | `4609cf7a-82af-432c-af14-9477dfbb9972` | [R3_verkko-v2.3.2_TTT_qc_pilot](https://s3-us-west-2.amazonaws.com/human-pangenomics/index.html?prefix=submissions/4609cf7a-82af-432c-af14-9477dfbb9972--R3_verkko-v2.3.2_TTT_qc_pilot/) |
| panpatch_v2ref | `73CFC2A4-A5A4-4605-ABBD-6A36D4B785B7` | [panpatch_pilot_v2_ref_qc](https://s3-us-west-2.amazonaws.com/human-pangenomics/index.html?prefix=submissions/73CFC2A4-A5A4-4605-ABBD-6A36D4B785B7--panpatch_pilot_v2_ref_qc/) |
| panpatch_ttt | — | not yet uploaded |

### QC output layout (per sample)

```
{SAMPLE}/
├── flagger/
│   ├── hifi/
│   │   ├── hmm_flagger/      # prediction BEDs, bigwigs, coverage, stats
│   │   └── read_alignments/  # BAM + BAI (mods preserved)
│   └── ont/
│       ├── hmm_flagger/
│       └── read_alignments/
├── nucflag/                  # misassembly BEDs (HiFi + ONT)
├── censat/                   # cenSat annotation BEDs (hap1 + hap2)
└── compleasm/                # BUSCO summary + tar (hap1 + hap2)
```

## Pipeline

QC was run using per-step Toil/WDL workflows submitted via `submit_batch.sh`. Source pipelines:

| Tool | WDL / repo |
|---|---|
| Flagger | [human-pangenomics/hpp_production_workflows](https://github.com/human-pangenomics/hpp_production_workflows) `hmm_flagger_end_to_end_with_mapping.wdl` |
| NucFlag | NucFlag WDL (nucflag v1.0.0) |
| CenSat | centromereAnnotation WDL |
| Compleasm | compleasm_single WDL |
