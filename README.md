# Candidate Sanger validation targets: *Chlorella* sp. HS2, ALE and HS19

Draft of 2026-12-24; **provisional, unpublished data**. Open `index.html` for the full page (tables, Venn diagram, evidence per site).

- **HS2 vs HS19:** 31 SNV sites tested. 5 are intermediate in HS2 Illumina (best candidates for a real HS19 shift, including missense CDA8_5 F198S and fasciclin T20A), 22 are already carried by HS2 Illumina (a question about the HS2 HiFi reference, not HS19 mutations), 1 unresolved, 3 inside a telomeric repeat (not usable).
- **ALE vs HS19 (provisional, bcftools only):** 25 ALE-only and 5 HS19-only sites after clean filtering; GATK and the remaining filters are pending.
- **Not done:** bench testing of the primers (designed in silico only); confirmation of the ALE-versus-HS19 list through GATK, reciprocal mapping and short-read filters.

![Venn](assets/venn_three_strains.png)

Data: `data/` and `assets/threeway_sites.tsv`.
