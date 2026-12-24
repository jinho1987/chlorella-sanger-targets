# Candidate Sanger validation targets: *Chlorella* sp. HS2, ALE and HS19

**English** · [한국어](#한국어) · Page: `index.html` (English), `ko.html` (한국어)

Draft of 2026-12-25; **provisional, unpublished data**. Open `index.html` for the full page (tables, Venn diagram, evidence per site).

- **HS2 vs HS19:** 31 SNV sites tested. 5 are intermediate in HS2 Illumina (best candidates for a real HS19 shift, including missense CDA8_5 F198S and fasciclin T20A), 22 are already carried by HS2 Illumina (a question about the HS2 HiFi reference, not HS19 mutations), 1 unresolved, 3 inside a telomeric repeat (not usable). bcftools and GATK agree at 24 of 31 sites.
- **ALE vs HS19:** 25 ALE-only and 5 HS19-only sites after clean filtering. After GATK, reciprocal, duplication and repeat checks, 13 ALE-only sites pass (1 with a repeat caution), 11 cannot be tested, 1 is not confirmed, and no HS19-only site passes all checks. The duplication and repeat checks are our own implementations.
- **Primers:** nine amplicons for the HS19-versus-HS2 sites, plus a primary and an alternate pair for three ALE-only sites (ptg000014l:288200, ptg000019l:872210, ptg000061l:329542), all designed in silico (primer3, screened by blastn against the HS2, ALE and HS19 assemblies); not tested at the bench.
- **Not done:** bench testing of the primers; primers for the other ALE-only sites (two repeat-embedded sites with ALE Illumina support are left out because Sanger is unlikely to read them); the manuscript's own duplication and repeat filters.

![Venn](assets/venn_three_strains.png)

Data: `data/` and `assets/threeway_sites.tsv`.

---

## 한국어

전체 페이지(표, 벤 다이어그램, 부위별 증거)는 `ko.html`을 여십시오. 2026-12-25 초안이며 **잠정 결과, 미발표 데이터**입니다.

- **HS2 vs HS19:** SNV 31개 부위를 검사했습니다. 5개는 HS2 Illumina에서 중간 빈도(실제 HS19 변화 후보, 미스센스 CDA8_5 F198S와 fasciclin T20A 포함), 22개는 HS2 Illumina에 이미 존재(HS19 돌연변이가 아니라 HS2 HiFi 기준에 관한 문제), 1개는 미해결, 3개는 텔로미어 반복 안에 있어 사용 불가입니다. bcftools와 GATK는 31개 중 24개 부위에서 일치합니다.
- **ALE vs HS19:** clean 필터 후 ALE 단독 25개, HS19 단독 5개. GATK, 상호 매핑, 중복, 반복 서열 검사 후 ALE 단독 13개가 통과(1개는 반복 서열 주의), 11개는 검사 불가, 1개는 확인되지 않았고, 모든 검사를 통과한 HS19 단독 부위는 없습니다. 중복 및 반복 서열 검사는 직접 구현한 것입니다.
- **프라이머:** HS19-vs-HS2 부위용 앰플리콘 9개와 ALE 단독 부위 3곳(ptg000014l:288200, ptg000019l:872210, ptg000061l:329542)의 주 쌍·대체 쌍을 in silico로 설계(primer3, HS2·ALE·HS19 어셈블리에 대해 blastn 검사). 실험 검증은 하지 않았습니다.

![벤 다이어그램](assets/venn_three_strains_ko.png)
