# Candidate Sanger validation targets: *Chlorella* sp. HS2, ALE and HS19

**English** · [한국어](#한국어) · Page: `index.html` (English), `ko.html` (한국어)

Draft of 2026-12-24; **provisional, unpublished data**. Open `index.html` for the full page (tables, Venn diagram, evidence per site).

- **HS2 vs HS19:** 31 SNV sites tested. 5 are intermediate in HS2 Illumina (best candidates for a real HS19 shift, including missense CDA8_5 F198S and fasciclin T20A), 22 are already carried by HS2 Illumina (a question about the HS2 HiFi reference, not HS19 mutations), 1 unresolved, 3 inside a telomeric repeat (not usable).
- **ALE vs HS19 (provisional, bcftools only):** 25 ALE-only and 5 HS19-only sites after clean filtering; GATK and the remaining filters are pending.
- **Primers:** ten amplicons designed in silico (primer3, screened by blastn against the three assemblies); not tested at the bench.
- **Not done:** bench testing of the primers; confirmation of the ALE-versus-HS19 list through GATK, reciprocal mapping and short-read filters.

![Venn](assets/venn_three_strains.png)

Data: `data/` and `assets/threeway_sites.tsv`.

---

## 한국어

전체 페이지(표, 벤 다이어그램, 부위별 증거)는 `ko.html`을 여십시오. 2026-12-24 초안이며 **잠정 결과, 미발표 데이터**입니다.

- **HS2 vs HS19:** SNV 31개 부위를 검사했습니다. 5개는 HS2 Illumina에서 중간 빈도(실제 HS19 변화 후보, 미스센스 CDA8_5 F198S와 fasciclin T20A 포함), 22개는 HS2 Illumina에 이미 존재(HS19 돌연변이가 아니라 HS2 HiFi 기준에 관한 문제), 1개는 미해결, 3개는 텔로미어 반복 안에 있어 사용 불가입니다.
- **ALE vs HS19(잠정, bcftools만):** clean 필터 후 ALE 단독 25개, HS19 단독 5개. GATK와 나머지 필터는 진행 중입니다.
- **프라이머:** 앰플리콘 10개를 in silico로 설계(primer3, 3개 어셈블리에 대해 blastn 검사). 실험 검증은 하지 않았습니다.

![벤 다이어그램](assets/venn_three_strains_ko.png)
