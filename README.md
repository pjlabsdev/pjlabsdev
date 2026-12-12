# Peter Jungwirth · PJ Labs

I develop [Genome for macOS](https://pjlabs.dev/en/) and open-source research tools in Rust. Genome lets you analyse whole-genome sequencing data locally on your Mac, from raw reads to a report.

<a href="https://pjlabs.dev/en/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://pjlabs.dev/screenshots/genome-window-01-en-dark.webp?v=20261026a"><img src="https://pjlabs.dev/screenshots/genome-window-01-en-light.webp?v=20261026a" width="100%" alt="Genome for macOS showing the main analysis workflow"></picture></a>

<p align="center">
  <a href="https://pjlabs.dev/screenshots/1024/genome-window-05-en-light.webp?v=20261026a"><picture><source media="(prefers-color-scheme: dark)" srcset="https://pjlabs.dev/screenshots/1024/genome-window-05-en-dark.webp?v=20261026a"><img src="https://pjlabs.dev/screenshots/1024/genome-window-05-en-light.webp?v=20261026a" width="49%" alt="Genome analysis options grouped by area"></picture></a>
  <a href="https://pjlabs.dev/screenshots/1024/genome-window-07-en-light.webp?v=20261026a"><picture><source media="(prefers-color-scheme: dark)" srcset="https://pjlabs.dev/screenshots/1024/genome-window-07-en-dark.webp?v=20261026a"><img src="https://pjlabs.dev/screenshots/1024/genome-window-07-en-light.webp?v=20261026a" width="49%" alt="Genome report sources and options"></picture></a>
</p>

[Genome for macOS](https://pjlabs.dev/en/) · [All repositories](https://github.com/pjlabsdev?tab=repositories)

## Research software

I’m particularly interested in what short reads can tell us about regions where several copies of a gene look nearly identical.

One question guides my work: **When do the reads support a precise result, and when should the software leave it open?** For example, [lpa-wgs](https://github.com/pjlabsdev/lpa-wgs) estimates the total number of KIV-2 repeats across both chromosomes. It reports separate counts only when the reads distinguish the two alleles.

| Project | What it reports | Cite |
| --- | --- | --- |
| [hla-wgs](https://github.com/pjlabsdev/hla-wgs) | HLA types and the resolution supported for each allele | [DOI](https://doi.org/10.5281/zenodo.24367469) |
| [kir-wgs](https://github.com/pjlabsdev/kir-wgs) | KIR gene copy numbers and allele assignments | [DOI](https://doi.org/10.5281/zenodo.24661388) |
| [lpa-wgs](https://github.com/pjlabsdev/lpa-wgs) | KIV-2 repeat counts, uncertainty intervals and LPA variants | [DOI](https://doi.org/10.5281/zenodo.24794404) |
| [brca12-wgs](https://github.com/pjlabsdev/brca12-wgs) | Germline variants in BRCA1 and BRCA2, with coverage and review details | [DOI](https://doi.org/10.5281/zenodo.24173638) |

For a closer look at how I evaluate these tools, see the [HLA validation results](https://github.com/pjlabsdev/hla-wgs/tree/main/validation/results/short_read_2026_11) and the [pjalign benchmarks](https://github.com/pjlabsdev/pjalign/tree/main/validation). The latter show how restricting alignment to target regions affects both runtime and mapping confidence.

## In development

- [Genome4](https://github.com/pjlabsdev/Genome4) brings the analysis tools together in a cross-platform Rust application.
- [pjalign](https://github.com/pjlabsdev/pjalign) aligns short reads to selected genomic regions or panels of related sequences.
- [gc-io](https://github.com/pjlabsdev/gc-io) handles genomic file formats in Rust. [anno-wgs](https://github.com/pjlabsdev/anno-wgs) annotates variants locally.
- [apoe-wgs](https://github.com/pjlabsdev/apoe-wgs) reports APOE diplotypes and the read evidence for phasing.

These tools are for research use only. They are not intended for clinical diagnosis.
