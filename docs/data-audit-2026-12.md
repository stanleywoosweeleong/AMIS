# AMIS microbe data audit (December 2026)

Every field of the AMIS microbe records was checked against published sources: culture collections (DSMZ, BacDive, ATCC, LPSN), the German biosafety lists (TRBA 460/466), regulators (US EPA, EU, Health Canada), WHO, product labels, and peer-reviewed papers. Each check gave one of four verdicts: **ok**, **partly** (partly right), **wrong**, or **unsupported** (no source found).

- Microbes checked: 83 of 83.
- Field checks: 2955 (ok 554, partly 553, wrong 123, unsupported 1725).
- The 13 *Bacillus*/*Paenibacillus* microbes (ids 6–15, 51–53) were checked in a second pass, also in December 2026.

## What was fixed in the app

**Safety warnings (en, ms, zh).** 33 microbes now carry a sourced safety warning. Before, only 4 had one, and 2 of those were understated.

- Risk group 2 human pathogens that had no warning or a weak one: *Klebsiella variicola*, *Enterobacter cloacae*, *Stenotrophomonas maltophilia*, *Chryseobacterium indologenes*, *Sphingomonas paucimobilis*, *Serratia marcescens*, *Burkholderia cepacia* (US EPA cancelled all its products in 2002–2003), *Pseudomonas aeruginosa*, *Nocardia asteroides*, *Pseudomonas putida* (type strain), *Candida tropicalis* (WHO high-priority fungal pathogen), *Aspergillus niger* and *A. awamori* (toxin-producing), *Purpureocillium lilacinum*, *Trichoderma longibrachiatum*.
- Label PPE and allergy warnings: *Beauveria bassiana*, *Metarhizium anisopliae*, *Isaria (Cordyceps) fumosorosea*, *Streptomyces lydicus* (Actinovate).
- *Bacillus cereus*: risk group 2 and a well-known cause of food poisoning; AMIS called it a beneficial microbe with only a "some strains opportunistic" note. It is now marked not for farm use, with propagation "lab only / do not" and its crop list removed.
- *Bacillus licheniformis*: some strains cause food poisoning and it is linked to abortion and mastitis in cattle; the old EcoGuard label required a respirator.
- Label PPE and allergy warnings for the *Bacillus* products: *B. subtilis*, *B. amyloliquefaciens*, *B. velezensis*, *B. pumilus* (also rare infections), *B. thuringiensis* (plus EFSA's advice against heavy sprays on leafy vegetables just before harvest) and Bti. A short hygiene note for *Paenibacillus glucanolyticus* (rare infections in very sick patients).
- Other: home-made LAB serum (*Lactobacillus plantarum*, *L. acidophilus*), cyanobacterial toxins, rare infections from *Herbaspirillum seropedicae* and *Yarrowia lipolytica*.

**On-farm multiplication stopped for risk group 2 organisms.** Farm propagation is now marked "lab only / do not" for *T. longibrachiatum*, *A. niger*, *A. awamori*, *C. tropicalis*, *B. cereus* and the other risk group 2 microbes. Their propagation text now says not to multiply them.

**Records corrected:**
- *Nocardia asteroides*: crop list removed; only bioremediation kept as a function.
- *Candida tropicalis*: benefits, application and notes rewritten (not a compost activator); maximum temperature 40 °C.
- *Klebsiella variicola*: the note that it is safe and separate from the pathogen *K. pneumoniae* is corrected.
- *P. aeruginosa*: ATCC 9721 is a biosafety level 2 lab strain, not a "non-pathogenic agricultural strain".
- Rhizobia host crops: *R. leguminosarum* nodulates pea, lentil, faba bean and common bean, not groundnut. *Sinorhizobium meliloti* nodulates alfalfa, not groundnut or soybean. *Mesorhizobium ciceri* nodulates chickpea only, and its maximum temperature is lowered to 32 °C (no growth at 37 °C).
- Names:

  | Old | New |
  |---|---|
  | *Glomus intraradices* | *Rhizophagus irregularis* |
  | *Glomus mosseae* | *Funneliformis mosseae* |
  | *Piriformospora* / "Sebacinales sp." | *Serendipita indica* |
  | *Rhodobacter* | *Cereibacter* |
  | *Isaria* | *Cordyceps* |
  | genus "Cyanobacteria" | *Trichormus* |
  | *Bacillus megaterium* | *Priestia megaterium* |
  | *Bacillus coagulans* | *Heyndrickxia coagulans* |
  | *B. thuringiensis israelensis* | *B. thuringiensis* subsp. *israelensis* |

- *Streptomyces lydicus*: it makes natamycin, not candicidin; it is a Rhizobium nodulation helper, not a mycorrhiza helper; label shelf life is 12 months.
- *Micromonospora*: mesophilic, not thermophilic; does not fix nitrogen.
- *Isaria (Cordyceps) fumosorosea*: needs high humidity; the "better UV tolerance" claim is removed; use within 30 days of opening.
- *Beauveria bassiana*: storage 4–29 °C per the label; diluted spray kept only the same day.
- *T. atroviride*: the registered use is pruning-wound treatment.
- LAB serum: rice wash plus milk does not reliably produce *Lactobacillus* (University of Hawai'i 2023).
- *Bacillus* group (second pass):
  - Many products sold as *B. subtilis* or *B. amyloliquefaciens* are *B. velezensis* by genome: QST 713 (Serenade), GB03, FZB42 (RhizoVital), D747 (Double Nickel, Amylo-X). AMIS now says so in the strain notes and lists FZB42 and D747 under *B. velezensis*.
  - *B. velezensis*: "SB3086 / Velifer / BASF" removed. SB3086 is *B. licheniformis*, and Velifer is a *Beauveria bassiana* insecticide.
  - *B. amyloliquefaciens*: Amylo-X contains D747, not TJ1000. Stargus is a different strain (F727).
  - *B. subtilis*: GB03 products (Kodiak, Companion) are no longer registered in the US; RhizoVital is FZB42, not FZB24; Becker Underwood is now BASF and Novozymes is now Novonesis.
  - *B. thuringiensis*: Agree is a Certis product (strain GC-91); DiPel, Javelin and Thuricide are three different kurstaki strains; strain tenebrionis (Novodor) is registered against Colorado potato beetle, so "not effective against beetles" is removed; trunk injection removed (not on any label).
  - Bti: Gnatrol contains AM65-52, not IPS-78; Aquabac is strain BMP 144 from Becker Microbial Products; storage is 15–30 °C, not below 4 °C.
  - *B. licheniformis*: mesophilic, not thermophilic; EcoGuard's US registration was cancelled in 2020; diluted spray keeps 8 hours, not 48.
  - *B. megaterium*: the AMIS strain/product pairs could not be found; replaced with BiomaPhos (strain CNPMS B119, Brazil) and the type strain. Optimum temperature 37 °C, not 26 °C.
  - *B. coagulans*: a human probiotic with no crop evidence; crop list removed; LactoSpore is Sabinsa strain MTCC 5856, and Unique IS-2 belongs to Unique Biotech; minimum temperature 22 °C, not 35 °C.
  - *Paenibacillus polymyxa*: "Cerall / Pp-B34" removed (Cerall is a *Pseudomonas chlororaphis* product). Only some strains fix nitrogen; E681 cannot.
  - *P. elgii* and *P. glucanolyticus*: no commercial product exists; the "commercial product" notes are corrected; KCTC 3832 and ATCC 55078 were wrong strain numbers.
  - Growth temperatures corrected where the type strain data disagree (no growth at 10 °C for *B. subtilis*, *B. pumilus*, *P. polymyxa*; *B. cereus* grows from 4 °C; *B. velezensis* up to 45 °C). *B. amyloliquefaciens*, *B. velezensis* and *B. pumilus* are aerobic, not facultative.
- Strain IDs, products and companies corrected for: *T. harzianum*, *T. viride*, *T. atroviride*, *T. longibrachiatum*, *Clonostachys rosea*, *Azotobacter vinelandii*, *Azospirillum lipoferum*, *R. leguminosarum*, *Bradyrhizobium japonicum*, *Gluconacetobacter*, *Anabaena azollae*, *S. meliloti*, *M. ciceri*, *Serratia marcescens*, *S. griseus*, *S. viridosporus*, *S. lydicus*, *Beauveria*, *Metarhizium*, *Pochonia*, *C. tropicalis*, *A. niger*, *A. awamori*.

## Third pass: checked against the MicrobeScope fact check (December 2026)
Each AMIS record was compared with the sourced values in MicrobeScope (`data/facts.js`, checked against its sources in December 2026). Changes:

- **Bug fixed from the renames.** After *Isaria*, *Rhodobacter* and *Piriformospora* were renamed, the app no longer recognised *Cordyceps fumosorosea* as an insect-killing fungus, *Cereibacter sphaeroides* as a photosynthetic bacterium or *Serendipita indica* as a phosphate solubiliser, so their dose classes were wrong. Fixed. The new genus names are also italicised now.
- **Latin names** made to match their genus: *Cereibacter sphaeroides*, *Cordyceps fumosorosea*, *Trichormus azollae* (with order Nostocales, family Nostocaceae).
- **Current classification** (LPSN): order Caryophanales for the 13 *Bacillus*/*Paenibacillus* records (Bacillales is now a synonym); Kitasatosporales for *Streptomyces*; family Azotobacteraceae for *Azotobacter*; Nitrobacteraceae for *Bradyrhizobium*; Paracoccaceae for *Cereibacter*; Aspergillaceae for *Aspergillus* and *Penicillium*; order Peronosporales for *Pythium*.
- ***Arthrobacter globiformis* is not cold-loving.** The type strain grows at 22–41 °C, best at 28 °C, and not at 10 or 15 °C (BacDive). Temperature changed from 4/20/30 to 22/28/41 °C. The "cryophilic / cold-adapted / highland" text (en, ms, zh) is removed, and the advisor no longer recommends it for highland farms.
- **Growth ranges** changed where a source contradicts AMIS (min/opt/max °C unless marked pH):

  | Microbe | Was | Now | Source |
  |---|---|---|---|
  | *T. harzianum* | opt 25 | opt 30 | Chaverri et al. 2015 |
  | *T. viride* | opt 22 | opt 25 | Jaklitsch et al. 2006 |
  | *T. asperellum* | opt 27; pH 5/6.5/8 | opt 30; pH 4.5/5.5/8.5 | Begoude et al. 2007 |
  | *T. atroviride* | opt 20 | opt 25 | US Patent 8,431,120 (strain SC1) |
  | *T. longibrachiatum* | opt 35; pH min 5, opt 7 | opt 30; pH min 2, opt 4 | Antal et al. 2005 |
  | *B. velezensis* | pH 5.5–8.8 | pH 5–10 | Ruiz-Garcia et al. 2005 |
  | *B. licheniformis* | opt 37 | opt 30 | Canada screening assessment; VetBact |
  | *B. thuringiensis* | min 15 | min 10 | Miller et al. 2016 |
  | *B. cereus* | pH 5–8.5 | pH 4.9–9.3 | US FDA Bad Bug Book |
  | *A. lipoferum* | max 40 | max 41 | BacDive |
  | *R. leguminosarum* | max 35 | max 37 | BacDive |
  | *P. aeruginosa* | 15–42; pH min 4.5 | 7–44; pH min 5 | BacDive |
  | *S. griseus* | min 15 | min 10 | BacDive |
  | *L. plantarum* | min 15; pH 4–7 | min 12; pH 3.4–8.8 | BacDive; Giraud et al. 1991 |
  | *L. acidophilus* | max 43 | max 45 | Gao et al. 2022; BacDive |
  | *Beauveria bassiana* | 15–32 | 8–35 | Fargues et al. 1997 |
  | *B. cepacia* | min 15 | min 5 | BacDive |
  | *E. cloacae* | 15–40 | 10–41 | BacDive |
  | *K. variicola* | min 20 | min 10 | BacDive |
  | *P. elgii* | pH 5.5–8 | pH 6–8.5 | BacDive |
  | *S. cerevisiae* | 15/30/40; pH opt 6 | 2.8/32.3/45.4; pH opt 4.5 | Salvadó et al. 2011 |
  | *Y. lipolytica* | max 37 | max 34 | Zieniuk & Fabiszewska 2019 |
  | *A. niger* | 15/30/42 | 6/35/47 | Canada screening assessment |
  | *A. awamori* | 20/35/42 | 6/35/47 | Canada screening assessment |
  | *C. fimi* | opt 30, max 40 | opt 28, max 41 | BacDive |
  | *P. lilacinum* | 15–37 | 8–38 | Wikipedia (isolate data) |
  | *S. maltophilia* | 10–40 | 25–42 (no growth at 10 °C) | BacDive |
  | *S. paucimobilis* | min 10 | min 25 (no growth at 10 °C) | BacDive |

  Where BacDive gives only tested points (for example "grows at 25 °C, not at 10 °C"), AMIS was changed only if its value contradicts them.
- **Oxygen:** *Priestia megaterium* aerobic (was facultative); *L. acidophilus* microaerophilic (was facultative); *Candida tropicalis* facultative (was aerobic; it ferments glucose).
- **Advisor:** the *T. atroviride* highland reason now says it grows at 5–30 °C (strain SC1), not "optimum 20 °C".

## Currency check (December 2026)
Names, classification, product registrations and company names were checked against current sources (LPSN, Species Fungorum / Catalogue of Life, the US EPA product database, the Bio-Pesticides DataBase, company pages). Changes:

- **Newer species names** (the display name and id stay the same): *Lactiplantibacillus plantarum* (was *Lactobacillus plantarum*), *Ensifer meliloti* (was *Sinorhizobium meliloti*), *Linnemannia elongata* (was *Mortierella elongata*), *Akanthomyces lecanii* (was *Lecanicillium lecanii*). Their dose classes and italics still work.
- **Classification (LPSN):** family Bartonellaceae for *Mesorhizobium* and *Phyllobacterium*; order Rhodospirillales for *Gluconacetobacter* and *Gluconobacter*; order Spirillales for *Nitrosomonas*; family Nodulariaceae for *Trichormus*.
- **Actinovate (*Streptomyces lydicus*):** the US registration moved to Novozymes BioAg (now Novonesis) as EPA Reg. 73314-20 in 2019. The current label gives a 24-month shelf life and requires a respirator with an R or P filter. Notes and safety warning updated (en, ms, zh).
- **Companies:** Novozymes is now Novonesis (*B. japonicum*, *P. bilaiae*); Chr. Hansen is now Novonesis (*L. acidophilus* LA-5); Italpollina is now Hello Nature.
- **Strain labels corrected:** *S. maltophilia* K279a is not the type strain (that is ATCC 13637); *L. enzymogenes* C3 is a research strain (the type strain is ATCC 29487).
- ***R. leguminosarum* notes:** hosts corrected to pea, lentil, faba bean and common bean (en, ms, zh); the notes still listed soybean, groundnut and cowpea.

Checked and still current: the US registrations of Serenade, Sonata, Taegro, Double Nickel, DiPel, XenTari, Novodor, VectoBac, Gnatrol, Agree, Javelin, Thuricide, Aquabac, T-22, SoilGard, Prestop, BotaniGard (GHA), balEnce and PFR-97; the EU approvals of the main *Trichoderma*, *Beauveria*, *Metarhizium*, *Lecanicillium* and *Purpureocillium* strains (Bio-Pesticides DataBase, June 2026).

Not verified (sites block scripts or gave no answer): EU status of the *Bacillus* strains, Canadian registrations, Lallemand products, the current owner of Prophyta (*P. lilacinum*), Polyversum's US registration, and whether the *B. cepacia* product's company was Helena Chemical or Stine Microbial Products. Novonesis has announced that Rovensa Next will sell Cell-Tech, TagTeam and Optimize in the US from the 2027 season; this is not reflected yet.

## Not changed, but not supported by sources
Most of the AMIS handling numbers have no published source and should be treated as rough guides, not facts. Since December 2026 the app marks them as **Estimate** (en: Estimate, ms: Anggaran, zh: 估计值) in the microbe details, on the library cards, in the copy/WhatsApp text and in the Excel exports, and spray-window hours are shown with "~". pH ranges are marked as estimates except for the 7 microbes whose range matches a source (ids 3, 5, 8, 13, 30, 34, 52). The estimated fields are:
- shelf life tables, opened and diluted shelf life
- survival days and hours
- fermentation recipes
- UV, heat, drought and salt ratings
- viability rates
- most pH ranges

- *Bacillus* group: crop lists are mostly broader than any label (durian, rubber, cocoa, lychee and others are on no label checked); they are kept but unsupported. *B. coagulans* is still listed as found in compost (the type strain is from milk; AMIS has no "food" habitat option).

Most crop lists repeat the same tropical crops (durian, rambutan, rubber and others) for which no trial was found. The fermentation fields for mycorrhizal fungi describe something impossible, since these fungi grow only on living roots. Their propagation is not impossible, though: on-farm production on host plants is documented.

## Every finding, by microbe
Verdicts **wrong** and **partly** are listed with the correction and source. "Unsupported" fields are counted only.


### 1. Trichoderma harzianum

AMIS gets the basic taxonomy right but its strain list is badly wrong (ICC 012 is T. asperellum, ATCC 20476 is now T. atroviride) and it ignores that T-22 and most commercial 'T. harzianum' are other species of the complex. Temperature optimum is about 30 °C, not 25 °C; the label says store refrigerated (AMIS says shelf-stable at room temperature), and no safety warning is given although the label requires a dust respirator. Most AMIS crops, shelf-life and propagation numbers have no source.

ok 6 · partly 14 · wrong 1 · unsupported 21

- **partly** `documentedCrops`: Product label supports banana, passion fruit, cucumber/melons (watermelon), lime, pomelo, corn and many vegetables; most other listed tropical crops (durian, rambutan, mangosteen, longan, lychee, jackfruit, cocoa, rubber, palm, soursop, dragon fruit, guava, cassava, coconut) unsupported. Label excludes sugarcane, rice and lemon. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **partly** `lifestyle`: Soil fungus that also colonises root surfaces (rhizosphere competent); mostly from soil ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC4885665))
- **partly** `functions`: antifungal/biocontrol/root health supported (product); 'pgpr' is a bacterial term - growth promotion by Trichoderma is reported (Harman 2004) but not 'PGPR' ([source](https://doi.org/10.1038/nrmicro797))
- **partly** `benefits`: Root rot / Fusarium suppression and mycoparasitism supported (label, review); 'soil enzyme stimulation' unsupported ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **partly** `application`: Seed treatment, drench, in-furrow, dips and chemigation are on the T-22 label; foliar spray not on T-22 label (T39 was sprayed on grapes); compost inoculant unsupported ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **partly** `temp`: Optimum ~30 °C for the complex; T. harzianum s. str. grows well at 35 °C, so max is above 35; some strains grow at 5 °C. AMIS opt 25 is low. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC4885665))
- **partly** `ph`: Culture growth reported at pH 2-6 (opt 4) for cold-tolerant Trichoderma strains and best biomass pH 4.6-6.8 in others; AMIS range plausible but no species source for 4.5-7.5 ([source](https://hrcak.srce.hr/en/110938))
- **partly** `storage_conditions`: T-22 label: store in original container under refrigeration; short periods at room temperature below 24 °C (75 °F) are fine ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **partly** `storage_temp`: Label says refrigerate; room temperature below 75 °F (24 °C) only for short periods ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **partly** `colonisation`: T-22 is described as growing onto roots as they develop (rhizosphere competent); 'strong' is a judgement ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **partly** `avoid_with`: T-22 label: do not tank-mix with imazalil, propiconazole, tebuconazole or triflumizole; copper was the most toxic metal to Trichoderma growth in vitro (Kredics 2003) ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **partly** `pesticide_compat`: Label: compatible with most pesticides but not certain azole fungicides ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **partly** `notes`: 'Shelf-stable at room temp' conflicts with the T-22 label (store refrigerated) ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))
- **wrong** `strains`: T-22 = RootShield/PlantShield (BioWorks) OK but re-identified as T. afroharzianum; T-39 Trichodex OK (registrant not verified); ICC 012 is wrong - it is T. asperellum (Remedier/Tenet with T. gamsii ICC 080), Trianum-P contains T-22; ATCC 20476 is now T. atroviride (BINAB strain), not T. harzianum ([source](https://publications.gc.ca/collections/collection_2022/sc-hc/h113-9/H113-9-2022-9-eng.pdf))
- **partly** `safety_warning`: Warning needed: risk group 1, but product label requires respirator and warns of allergic sensitisation; rare infections in immunocompromised people ([source](https://www3.epa.gov/pesticides/chem_search/ppls/068539-00004-20220928.pdf))

### 2. Trichoderma viride

AMIS treats T. viride as a tropical farm biocontrol agent, but true T. viride is a temperate fungus with a 25 °C optimum, and the products sold as 'T. viride' are other species (Indian TNAU strain = T. asperelloides; Binab strain = T. atroviride). The strain list and crop list are unsupported or wrong, and AMIS omits the allergen flag in TRBA 460.

ok 7 · partly 5 · wrong 1 · unsupported 29

- **partly** `functions`: Biocontrol supported only via misidentified/renamed product strains; 'compost_activator' unsupported ([source](https://www.benthamopen.com/ABSTRACT/TOBIOTJ-7-7))
- **partly** `benefits`: 'Cellulase producer' refers mainly to strain QM6a, now T. reesei; Pythium suppression and decomposition claims not sourced for true T. viride ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC2104735))
- **partly** `temp`: Optimum 25 °C in culture, much slower at 30 °C; cold-tolerant strains grow at 5 °C. AMIS opt 22 / max 30 roughly right; min 12 too high. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC2104735))
- **partly** `avoid_with`: Copper most toxic metal to Trichoderma (incl. T. viride) in vitro; 'broad-spectrum fungicides' generic ([source](https://hrcak.srce.hr/en/110938))
- **wrong** `strains`: Tv-1: Indian 'T. viride' TNAU strain is T. asperelloides; Binab T is T. polysporum ATCC 20475 + ATCC 20476 (now T. atroviride), not 'G.v. 41-A'; NRRL 13219 not verified ([source](https://archive.epa.gov/oppsrrd1/registration_review/web/pdf/trichoderma_summary.pdf))
- **partly** `safety_warning`: A mild warning is warranted: TRBA 460 RG1 with allergen flag 'A'; rare infections in immunocompromised people ([source](https://www.baua.de/DE/Angebote/Regelwerk/TRBA/TRBA-460.html))

### 3. Trichoderma asperellum

AMIS's taxonomy is right and its T34 strain is real, but the Eco-Hope (SKT-1) company is wrong (Kumiai, not Sumitomo), and important products (ICC 012 in Remedier) are missing. Temperature/pH ranges are roughly in line with culture data (best growth ~30 °C, pH 4.5-6.5); foliar use, Botrytis suppression and most AMIS-only numbers have no source.

ok 7 · partly 9 · wrong 0 · unsupported 25

- **partly** `functions`: antifungal/biocontrol supported (products); 'pgpr' is a bacterial term; stress tolerance not sourced ([source](https://eur-lex.europa.eu/eli/reg_impl/2012/1238/oj))
- **partly** `benefits`: Induced resistance plausible (genus-level review); Botrytis suppression and root hair promotion not sourced for registered strains ([source](https://doi.org/10.1038/nrmicro797))
- **partly** `application`: Registered uses are soil/growing-media application and seed soaking; foliar spray not found ([source](https://publications.gc.ca/collections/collection_2025/sc-hc/h113-9/H113-9-2025-10-eng.pdf))
- **partly** `temp`: Fastest growth at 30 °C in culture (tested 20-30 °C); AMIS opt 27 close; min/max not sourced ([source](https://orbi.uliege.be/bitstream/2268/36833/1/N%C2%B0300-Begoude%202007.pdf))
- **partly** `ph`: Grew at pH 4.5-8.5, fastest at 4.5-6.5; AMIS opt 6.5 at upper end, min 5 too high ([source](https://orbi.uliege.be/bitstream/2268/36833/1/N%C2%B0300-Begoude%202007.pdf))
- **partly** `propagation_notes`: T34 is a real EU strain, but ICC012 is a T. asperellum strain marketed with T. gamsii; 'triggers stronger SAR' unsupported ([source](https://publications.gc.ca/collections/collection_2022/sc-hc/h113-9/H113-9-2022-9-eng.pdf))
- **partly** `notes`: Induced resistance is reported for Trichoderma in general; strain-specific ([source](https://doi.org/10.1038/nrmicro797))
- **partly** `strains`: T34 Asperello OK (Biocontrol Technologies). SKT-1 Eco-Hope is T. asperellum but made by Kumiai Chemical, not Sumitomo. Missing ICC 012 (Remedier). ([source](https://www.jstage.jst.go.jp/article/jpestics/32/2/32_2_141/_article))
- **partly** `safety_warning`: Low risk (RG1) but EU evaluation flags T34 as potential sensitiser; brief handling advice needed ([source](https://www.anses.fr/sites/default/files/phyto/evaluations/T34BIOCONT_PMAJ_2023-2375_PARTA.pdf))

### 4. Trichoderma atroviride

AMIS mislabels both strains: I-1237 is Esquive WP from Agrauxine (not Tenet/Isagro) and P1 is a research strain, not Primastop. The real farm use of T. atroviride is protecting grapevine pruning wounds, not seed or nursery drenches, and the listed tropical crops are unsupported. Its 'heat-sensitive' note is supported (strain SC1 does not grow at 35 °C).

ok 6 · partly 5 · wrong 2 · unsupported 28

- **partly** `functions`: antifungal supported (product); 'phytohormone' and 'root' unsupported ([source](https://www.anses.fr/system/files/phyto/evaluations/ESQUIVEWP_PREV_2013-0532_Ans.pdf))
- **wrong** `application`: Registered use is pruning-wound treatment, not seed treatment or nursery drench (none found) ([source](https://www.anses.fr/system/files/phyto/evaluations/ESQUIVEWP_PREV_2013-0532_Ans.pdf))
- **partly** `heat_resistance`: SC1 does not grow at 35 °C and dies after 30 days at 35 °C - heat sensitivity supported for that strain ([source](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8431120))
- **partly** `temp`: SC1: optimum 25 °C, no growth at 35 °C; survives -1 to 5 °C; P1 grows at 10 °C. AMIS opt 20/max 28 plausible but strain-dependent ([source](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8431120))
- **partly** `notes`: Heat sensitivity is supported for strain SC1 ([source](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8431120))
- **wrong** `strains`: I-1237 is sold as Esquive WP by Agrauxine, not 'Tenet' by Isagro (Tenet = T. asperellum ICC012 + T. gamsii ICC080). P1 is a research strain (ATCC 74058), not Primastop (Primastop is Clonostachys/Gliocladium catenulatum J1446). ([source](https://eur-lex.europa.eu/eli/reg_impl/2013/17/oj))
- **partly** `safety_warning`: Low risk (RG1) but EU approval flags potential sensitisation; brief handling advice needed ([source](https://eur-lex.europa.eu/eli/reg_impl/2013/17/oj))

### 5. Trichoderma longibrachiatum

Most serious error in this batch: AMIS recommends farm propagation of T. longibrachiatum and gives no safety warning, but it is a risk group 2 opportunistic human pathogen that grows at 40-42 °C and has caused fatal infections. ITEM 908 is a T. harzianum strain, no registered product exists, and crops and most numbers are unsupported.

ok 8 · partly 4 · wrong 5 · unsupported 25

- **partly** `functions`: Nematode control only lab/pot studies; other functions unsupported ([source](https://www.frontiersin.org/articles/10.3389/fpls.2017.01491/full))
- **partly** `benefits`: High-temperature tolerance correct (grows at 40-42 °C); nematode suppression only research; cellulose digestion unsupported ([source](https://publicatio.bibl.u-szeged.hu/513/2/AMIH2005.pdf))
- **partly** `temp`: Optimum 30 °C (not 35); grows at 40-42 °C. AMIS max 45 not sourced ([source](https://publicatio.bibl.u-szeged.hu/513/2/AMIH2005.pdf))
- **wrong** `propagation_category`: Should not be farm-propagated: TRBA 460 risk group 2 opportunistic human pathogen ([source](https://www.baua.de/DE/Angebote/Regelwerk/TRBA/TRBA-460.html))
- **wrong** `propagation_method`: Farm SSF of a risk group 2 species is unsafe and not recommended ([source](https://www.baua.de/DE/Angebote/Regelwerk/TRBA/TRBA-460.html))
- **wrong** `propagation_notes`: 'Very feasible' farm propagation ignores human health risk; nematode claim only research ([source](https://www.baua.de/DE/Angebote/Regelwerk/TRBA/TRBA-460.html))
- **partly** `notes`: Thermotolerance correct, but AMIS omits that this is what makes it a human pathogen ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC88664))
- **wrong** `strains`: ITEM 908 is a T. harzianum strain (EU-assessed with T-22), not T. longibrachiatum; MK1 not verified ([source](https://doi.org/10.2903/j.efsa.2013.3055))
- **wrong** `safety_warning`: A strong warning is needed: TRBA 460 risk group 2; causes serious infections in immunocompromised people ([source](https://www.baua.de/DE/Angebote/Regelwerk/TRBA/TRBA-460.html))

### 6. Bacillus subtilis

B. subtilis is a risk group 1 soil bacterium with EFSA QPS status (strains must lack toxin activity). Most AMIS strains for it are now filed under B. velezensis or B. amyloliquefaciens, and Kodiak/Companion (GB03) are no longer EPA-active. Products need a respirator and gloves because the dust can cause allergy.

ok 4 · partly 10 · wrong 2 · unsupported 6

- **wrong** `strains: GB03 -> Kodiak/Companion -> Bayer/Growth Products`: GB03 is B. velezensis (Fan 2017) / B. amyloliquefaciens (genome 2014). Kodiak US registrations inactive since 2014-15; Companion moved to DPH Biologicals and inactive since 2020. ([source](https://ordspub.epa.gov/ords/pesticides/cswu/ppls/264-970))
- **wrong** `safety_warning`: Risk group 1, but labels require a respirator and gloves because product dust can cause allergic sensitization; EFSA QPS requires absence of toxigenic activity. A short handling warning is needed. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01152-20220217.pdf))
- **partly** `taxonomy`: Bacteria; Bacillota (formerly Firmicutes); Bacilli; LPSN now lists order Caryophanales (Bacillales is the long-used name); Bacillaceae. ([source](https://lpsn.dsmz.de/genus/bacillus))
- **partly** `functions`: Antifungal/biocontrol: yes (registered products). PGPR/ISR: lab and product evidence, mostly from strains now classed as B. velezensis. Phytohormone and stress tolerance: no source checked. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01152-20220217.pdf))
- **partly** `benefits`: Broad-spectrum label claims and spores are correct. Iturin-type lipopeptides are typical of B. velezensis strains like QST 713 (Fan 2018), not of B. subtilis in general. ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2018.02491/full))
- **partly** `documentedCrops`: Serenade label covers tomato, pepper, cucurbits, citrus, mango, papaya, banana, pineapple, corn, okra, turf, ornamentals. Cocoa, rubber, lychee, longan, rambutan, guava, jackfruit, soursop, lemongrass not found on US labels checked. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01152-20220217.pdf))
- **partly** `temp`: Type strain: growth 22-55 °C, optimum 30 °C, NO growth at 10 °C. ([source](https://bacdive.dsmz.de/strain/1172))
- **partly** `propagation_category / activation_method / propagation_method / propagation_difficulty / propagation_gram_type`: Gram-positive is correct. Activation advice (molasses, 30 min soak) is not on the EPA labels checked; labels say mix product with water and spray/drench. AMIS rightly advises against farm propagation; 'easy' difficulty conflicts with that advice. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01152-20220217.pdf))
- **partly** `strains: QST 713 -> Serenade ASO/Max -> Bayer`: Product and company correct (active EPA 264-1152, 264-1151; label allows organic production). But QST 713 is B. velezensis by genome (Pandin 2018) and B. amyloliquefaciens in EU law; listed twice in AMIS (also under #8). ([source](https://pubmed.ncbi.nlm.nih.gov/29702132/))
- **partly** `strains: MBI 600 -> Subtilex -> Becker Underwood`: Product is Subtilex NG (alt. Serifel NG), now BASF. EPA renamed the strain B. amyloliquefaciens MBI 600; Samaras 2021 genome study says B. subtilis. Species unresolved. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/071840-00008-20181114.pdf))
- **partly** `strains: FZB24 -> Taegro/RhizoVital -> Novozymes/ABiTEP`: Taegro (FZB24) is right, Novozymes now part of Novonesis. RhizoVital contains FZB42, not FZB24. FZB24 is filed as B. amyloliquefaciens (EU) / B. subtilis var. amyloliquefaciens (EPA). ([source](https://ordspub.epa.gov/ords/pesticides/cswu/ppls/70127-12))
- **partly** `notes`: Do-not-propagate advice is sound. 'Most versatile' is not a sourced claim, and the best-known products are now B. velezensis. ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2018.02491/full))

### 7. Bacillus amyloliquefaciens

B. amyloliquefaciens is risk group 1 with EFSA QPS status, but AMIS's farm strains (FZB42, D747) are B. velezensis by genome studies. Amylo-X is D747 (not TJ1000) and Stargus is strain F727 from Marrone/ProFarm, not Certis. Products need respirator and gloves.

ok 2 · partly 12 · wrong 2 · unsupported 6

- **wrong** `strains: TJ1000 -> Amylo-X -> Intrachem Bio Italia`: Amylo-X contains D747 (EPA alt. brand of 70051-107; EU D747). TJ1000 (ATCC BAA-390) is a wheat-foliage strain with no EU product found. ([source](https://ordspub.epa.gov/ords/pesticides/cswu/ppls/70051-107))
- **wrong** `safety_warning`: Risk group 1, but labels require respirator and gloves (allergic sensitization). Warning needed. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00107-20170615.pdf))
- **partly** `name / latin / genus / type`: Valid name, but most AMIS strains (FZB42, D747) are B. velezensis by genome. ([source](https://lpsn.dsmz.de/species/bacillus-velezensis))
- **partly** `taxonomy`: Bacteria; Bacillota (formerly Firmicutes); Bacilli; LPSN now lists order Caryophanales (Bacillales is the long-used name); Bacillaceae. ([source](https://lpsn.dsmz.de/genus/bacillus))
- **partly** `paddy_niche`: Double Nickel (D747) label lists rice blast and sheath blight on cereals incl. rice (foliar). Rhizosphere claim not checked. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00107-20170615.pdf))
- **partly** `functions`: Antifungal/biocontrol: product. PGPR: field data for FZB42/FZB24 (B. velezensis). Phytohormone: not checked. ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2018.02491/full))
- **partly** `benefits`: Lipopeptides (iturins, fengycin) in D747 products and blast on label are supported. Cytokinin production: no source found. ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2018.02491/full))
- **partly** `application`: Label: foliar, soil, drip/sprinkler chemigation. Seed treatment not on the D747 label checked. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00107-20170615.pdf))
- **partly** `temp`: Type strain: optimum 30-40 °C; growth 30-45 °C; no growth at 10 °C or 55 °C; none above 50 °C. ([source](https://bacdive.dsmz.de/strain/598))
- **partly** `oxygen`: Type strain listed as obligate aerobe (CIP); only a machine prediction says facultative. ([source](https://bacdive.dsmz.de/strain/598))
- **partly** `source`: Type strain is from soil/industrial fermentation; rhizosphere strains are mostly B. velezensis. ([source](https://bacdive.dsmz.de/strain/598))
- **partly** `propagation_category / activation_method / propagation_method / propagation_difficulty / propagation_gram_type`: Gram-positive is correct. Activation advice (molasses, 30 min soak) is not on the EPA labels checked; labels say mix product with water and spray/drench. AMIS rightly advises against farm propagation; 'easy' difficulty conflicts with that advice. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00107-20170615.pdf))
- **partly** `strains: D747 -> Double Nickel/Stargus -> Certis USA`: D747 = Double Nickel and Amylo-X (Certis, active EPA). Stargus is a different strain (F727, Marrone/ProFarm). Label allows organic production. D747 should be named B. velezensis (Fan 2018). ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00107-20170615.pdf))
- **partly** `strains: FZB42 -> RhizoVital 42 -> ABiTEP`: Triple is correct, but FZB42 is B. velezensis (DSM 23117) and should be listed under AMIS #8. ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-23117))

### 8. Bacillus velezensis

B. velezensis is the correct current name for most top Bacillus biofungicide strains (QST 713, D747, FZB42, GB03); it is risk group 1 with EFSA QPS status. AMIS's SB3086/Velifer/BASF entry is wrong (SB3086 is B. licheniformis; Velifer is a Beauveria insecticide). The type strain is aerobic, grows at 15-45 °C, not up to 50 °C.

ok 5 · partly 9 · wrong 3 · unsupported 5

- **wrong** `oxygen`: Type strain is respiratory and did not grow anaerobically (with nitrate or fumarate). ([source](https://typeset.io/pdf/bacillus-velezensis-sp-nov-a-surfactant-producing-bacterium-4cuk8f2zw6.pdf))
- **wrong** `strains: SB3086 -> Velifer -> BASF`: SB3086 is Bacillus licheniformis (Novozymes Green Releaf, EPA inactive 2020). Velifer is BASF's Beauveria bassiana PPRI 5339 insecticide. Remove. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070127-00002-20030204.pdf))
- **wrong** `safety_warning`: Risk group 1 and QPS, but registered products carry an allergy (sensitization) warning and require respirator and gloves. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01152-20220217.pdf))
- **partly** `taxonomy`: Bacteria; Bacillota (formerly Firmicutes); Bacilli; LPSN now lists order Caryophanales (Bacillales is the long-used name); Bacillaceae. ([source](https://lpsn.dsmz.de/genus/bacillus))
- **partly** `documentedCrops`: Banana, pineapple, cucurbits on Serenade/Double Nickel labels. Durian, mangosteen, passion fruit, rubber not found in sources checked. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01152-20220217.pdf))
- **partly** `benefits`: Lipopeptides, root colonisation and volatiles are documented for FZB42. 'Strongest iturin producer' is not a sourced claim. ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2018.02491/full))
- **partly** `temp`: Species description: 15-45 °C (max 45, not 50); no optimum given. ([source](https://typeset.io/pdf/bacillus-velezensis-sp-nov-a-surfactant-producing-bacterium-4cuk8f2zw6.pdf))
- **partly** `ph`: Grows at pH 5-10. ([source](https://typeset.io/pdf/bacillus-velezensis-sp-nov-a-surfactant-producing-bacterium-4cuk8f2zw6.pdf))
- **partly** `source`: Type strain from brackish river water; FZB42 from soil; species common in soil/roots. ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-23117))
- **partly** `propagation_category / activation_method / propagation_method / propagation_difficulty / propagation_gram_type`: Gram-positive is correct. Activation advice (molasses, 30 min soak) is not on the EPA labels checked; labels say mix product with water and spray/drench. AMIS rightly advises against farm propagation; 'easy' difficulty conflicts with that advice. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01152-20220217.pdf))
- **partly** `missing strains`: FZB42 (RhizoVital), D747 (Double Nickel/Amylo-X) and GB03 belong here. ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2017.00022/full))
- **partly** `notes`: Strain-specific activity and use of registered products is sound advice. 'Outperforms subtilis' is not a sourced claim. ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2018.02491/full))

### 9. Bacillus pumilus

B. pumilus is risk group 1 with EFSA QPS status (must lack toxin activity); some strains have caused rare infections or food illness, and labels need a respirator. Sonata ASO (QST 2808, Bayer) is the only active US product found; GB34 products are inactive. The type strain is a strict aerobe that does not grow at 10 °C, so AMIS oxygen and minimum temperature are wrong.

ok 4 · partly 8 · wrong 2 · unsupported 7

- **wrong** `oxygen`: Type strain is an obligate aerobe. ([source](https://bacdive.dsmz.de/strain/756))
- **wrong** `safety_warning`: Risk group 1, but rare human infections and toxin-producing strains exist; Sonata label requires respirator and gloves. Warning needed. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01153-20200203.pdf))
- **partly** `taxonomy`: Bacteria; Bacillota (formerly Firmicutes); Bacilli; LPSN now lists order Caryophanales (Bacillales is the long-used name); Bacillaceae. ([source](https://lpsn.dsmz.de/genus/bacillus))
- **partly** `documentedCrops`: Sonata label covers corn, cucurbits, tomato, pepper, okra, papaya, vegetables. Guava not found. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01153-20200203.pdf))
- **partly** `functions`: Biocontrol (product) and ISR (field) supported. Stress tolerance in crops: no source checked. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01153-20200203.pdf))
- **partly** `benefits`: ISR supported (INR7, SE34). The bacterium itself tolerates 10% salt; crop salinity/drought benefit not sourced. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC4214988/))
- **partly** `application`: Main registered use of Sonata is foliar spray; drench and seed sub-label also exist. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01153-20200203.pdf))
- **partly** `temp`: Type strain: 22-45 °C; NO growth at 10 °C. Max 45 is right. ([source](https://bacdive.dsmz.de/strain/756))
- **partly** `propagation_category / activation_method / propagation_method / propagation_difficulty / propagation_gram_type`: Gram-positive is correct. Activation advice (molasses, 30 min soak) is not on the EPA labels checked; labels say mix product with water and spray/drench. AMIS rightly advises against farm propagation; 'easy' difficulty conflicts with that advice. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000264-01153-20200203.pdf))
- **partly** `strains: SE34 -> none -> research`: SE34 is known for induced disease resistance (pea root rot, tomato), not salinity/drought in sources found. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC158019/))

### 10. Bacillus megaterium (now Priestia megaterium)

Priestia megaterium (old name Bacillus megaterium) is a risk group 1, EFSA QPS soil bacterium. Its phosphate-solubilising role has real field evidence and a registered Brazilian product (BiomaPhos, strain B119) for maize and sugarcane. AMIS uses the old name, gives unverifiable strains (ATCC 55667, IAM 1030), a wrong optimum temperature and 'facultative' oxygen use.

ok 2 · partly 9 · wrong 1 · unsupported 9

- **wrong** `strains`: Neither triple could be verified. A verified product strain is CNPMS B119 (BiomaPhos, Embrapa/Simbiose, Brazil). Type strain is DSM 32 = ATCC 14581 = IAM 13418. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC11233657/))
- **partly** `name / latin`: Old name. Current correct name is Priestia megaterium (Gupta et al. 2020). ([source](https://lpsn.dsmz.de/species/priestia-megaterium))
- **partly** `type / genus`: Bacterium, but genus is now Priestia. ([source](https://lpsn.dsmz.de/species/priestia-megaterium))
- **partly** `taxonomy`: LPSN now places Bacillaceae in order Caryophanales; phylum, class and family are correct. ([source](https://lpsn.dsmz.de/species/priestia-megaterium))
- **partly** `documentedCrops`: Field evidence found for maize and sugarcane only. 'corn' and 'maize' are the same crop. Others not checked/not found. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC11233657/))
- **partly** `functions`: Phosphate solubilisation and PGPR are supported; auxin production by some strains. Potassium solubilisation not found in sources opened. ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-bacillus-megaterium.html))
- **partly** `benefits`: P solubilisation (organic acids) and vitamin B12 production are supported. Cytokinin synthesis not found. B119 makes phosphatase (organic P) per Embrapa. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC8390425/))
- **partly** `application`: Seed treatment (maize) and in-furrow spray at planting (sugarcane) are documented. Fertigation not documented. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC11233657/))
- **partly** `temp`: Species min 3-10 °C, opt 37 °C, max about 40-45 °C. Opt 26 °C is not supported. ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-bacillus-megaterium.html))
- **partly** `oxygen`: Type strain DSM 32 is listed as aerobe in BacDive (one source says obligate aerobe). ([source](https://bacdive.dsmz.de/strain/733))

### 11. Bacillus licheniformis

Bacillus licheniformis (name current) is risk group 1 and EFSA QPS, but only for strains shown to be non-toxigenic; some strains cause food poisoning and it is linked to abortion in livestock. The AMIS product EcoGuard (SB3086, Novozymes) is real but its US registration was cancelled in 2020. AMIS wrongly calls it thermophilic and lacks a handling warning.

ok 4 · partly 7 · wrong 4 · unsupported 7

- **wrong** `shelf_life_diluted_hours`: EcoGuard label: use diluted product within 8 hours; do not store diluted product more than 24 hours. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070127-00002-20130906.pdf))
- **wrong** `propagation_* / activation_method / propagation_notes`: Gram-positive is correct, but the species is mesophilic (grows best about 30 °C; up to 55 °C), not thermophilic and not 'the most thermostable Bacillus'. Water temperature advice is unsupported. ([source](https://www.vetbact.org/?artid=12))
- **wrong** `notes`: Not thermophilic (mesophilic, optimum about 30 °C). Compost claim unsupported. ([source](https://www.vetbact.org/?artid=12))
- **wrong** `safety_warning`: Risk group 1 and EFSA QPS only for strains without toxigenic activity. Some strains cause food poisoning and livestock abortion/mastitis; the registered label required protective clothing and a respirator. A short handling warning is needed. ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/final-screening-assessment2.html))
- **partly** `taxonomy`: LPSN now uses order Caryophanales; rest correct. ([source](https://lpsn.dsmz.de/species/bacillus-licheniformis))
- **partly** `documentedCrops`: Only turf (plus ornamentals and conifers) is backed by a registered label. The tropical crop list is not supported by sources found. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070127-00002-20130906.pdf))
- **partly** `functions`: Antifungal/biocontrol supported (SB3086, lab data). PGPR and compost activator not confirmed in sources opened. ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/final-screening-assessment2.html))
- **partly** `application`: Foliar spray and soil drench are on the EPA label; compost use not confirmed. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070127-00002-20130906.pdf))
- **partly** `temp`: 15-55 °C, optimum 30-40 °C (Canada); best about 30 °C (VetBact). ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/final-screening-assessment2.html))
- **partly** `storage_conditions / storage_temp`: EcoGuard label: store at 4-35 °C (40-95 °F), avoid long storage when warm or in sun. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070127-00002-20130906.pdf))
- **partly** `strains`: SB3086 = EcoGuard = Novozymes is correct, but the EPA registration was cancelled in Jan 2020 and Novozymes is now Novonesis. ATCC 14580 is the type strain (= DSM 13). ([source](https://ordspub.epa.gov/ords/pesticides/cswu/ppls/70127-2))

### 12. Bacillus thuringiensis

Bacillus thuringiensis is a risk group 1 soil and insect bacterium. It is the active ingredient of many registered caterpillar insecticides (DiPel, XenTari, Agree, Javelin, Thuricide) and of the beetle product Novodor. AMIS mixes up strains and companies, wrongly says Bt does not work on beetles, and has no handling warning even though labels require gloves and a respirator.

ok 6 · partly 13 · wrong 1 · unsupported 4

- **wrong** `safety_warning`: A handling warning is needed: labels require gloves, long sleeves and a particulate respirator for mixers/applicators because of allergy risk, plus a 4-hour REI. EFSA: Bt is not QPS and is in the B. cereus group (food-poisoning concern if many live spores remain on food at harvest). ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00039-20260901.pdf))
- **partly** `taxonomy`: Bacteria / Bacillota / Bacilli / Caryophanales / Bacillaceae. LPSN now treats Bacillales as a synonym of Caryophanales; BacDive lists order Caryophanales. Phylum, class and family are correct. ([source](https://lpsn.dsmz.de/family/bacillaceae))
- **partly** `application`: Foliar spray (ground, aerial) and chemigation are on the labels. No trunk-injection use found on DiPel DF or XenTari labels. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00039-20260901.pdf))
- **partly** `uv_resistance / heat / drought / salt`: EFSA: spores sprayed on plants are quickly inactivated by UV, so UV resistance is low rather than medium. Heat, drought and salt ratings not checked. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC8535438/))
- **partly** `temp`: Optimum 28-30 °C reported for strain ABTS-351 (EFSA); type strain grows at 30-37 °C (BacDive). No species min/max found. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC8535438/))
- **partly** `ph`: Optimum pH 6.8-7.2 for strain ABTS-351 (EFSA). Min/max not found. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC8535438/))
- **partly** `soil_survival_days / leaf_survival_hours`: EFSA: spores can remain viable in soil for years (so 30 days is too short); on sprayed leaves spores are quickly inactivated by UV. No exact numbers found. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC8535438/))
- **partly** `storage_conditions / storage_temp`: DiPel DF label: store in a dry place out of sunlight; no temperature given. Novodor label: 40-50 °F (4-10 °C) recommended for best stability. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00039-20260901.pdf))
- **partly** `activation_method`: Label: mix with water; a spreader-sticker may be added for hard-to-wet crops. The 24-hour limit was not checked. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00039-20260901.pdf))
- **partly** `source`: Found in soil (EFSA), but the type strain came from an insect (Mediterranean flour moth). ([source](https://bacdive.dsmz.de/strain/1006))
- **partly** `notes`: Caterpillar targets correct (DiPel lists corn earworm/cotton bollworm, armyworms). But the tenebrionis strain AMIS itself lists (Novodor) is registered against Colorado potato beetle, so 'not effective against beetles' is wrong for that strain. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00048-20090402.pdf))
- **partly** `strain: kurstaki (Btk)`: Three different kurstaki strains: DiPel = ABTS-351 (Sumitomo Biorational, formerly Valent); Javelin = SA-11 (Certis); Thuricide = SA-12 (Certis). ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00039-20260901.pdf))
- **partly** `strain: aizawai (Bta)`: XenTari = aizawai ABTS-1857 (Sumitomo Biorational, formerly Valent). Agree = aizawai GC-91 from Certis USA, not Valent. ([source](https://ordspub.epa.gov/ords/pesticides/cswu/ppls/70051-47))
- **partly** `strain: tenebrionis (Btt)`: Novodor FC = tenebrionis NB-176, EPA Reg. 73049-48, now Sumitomo Biorational. Label also covers elm leaf beetle; crops potato, tomato, eggplant. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00048-20090402.pdf))

### 13. Bacillus cereus

Bacillus cereus is a risk group 2 soil bacterium and a well-known cause of food poisoning; EFSA does not give it QPS status. No currently registered farm product was found: strain BP01 was sold in cotton plant regulators (Pix Plus) but all registrations were cancelled in 2019-2020, and UW85 stayed a research strain. AMIS understates the health risk, wrongly calls BP01 a research isolate, and lists many crops that could not be sourced.

ok 6 · partly 6 · wrong 2 · unsupported 9

- **wrong** `strain: BP01`: BP01 was an EPA-registered strain in cotton plant-regulator products (Pix Plus with mepiquat chloride; Arysta, earlier BASF); all registrations cancelled 2019-2020. Gibberellin production not verified. ([source](https://ordspub.epa.gov/ords/pesticides/cswu/ppls/66330-351))
- **wrong** `safety_warning`: Needs a clear warning: risk group 2 (DSMZ/TRBA), known food-poisoning organism, not QPS (EFSA), no currently registered farm product in the US. Do not propagate; gloves and hygiene; keep away from food. ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-31))
- **partly** `taxonomy`: Bacteria / Bacillota / Bacilli / Caryophanales / Bacillaceae. LPSN now treats Bacillales as a synonym of Caryophanales; BacDive lists order Caryophanales. Phylum, class and family are correct. ([source](https://lpsn.dsmz.de/family/bacillaceae))
- **partly** `application`: UW85 was tested as a seed coating; BP01 was a foliar spray on cotton. No soil-drench product found. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC183411/))
- **partly** `uv_resistance / heat / drought / salt`: FDA: tolerates 7.5% salt; spores are very tough. Other ratings not checked. ([source](https://www.fda.gov/media/83271/download))
- **partly** `temp`: FDA: minimum 4 °C, optimum 28-35 °C, maximum 48 °C. Type strain did not grow at 10 °C. ([source](https://www.fda.gov/media/83271/download))
- **partly** `ph`: FDA: grows from pH 4.9 to 9.3. ([source](https://www.fda.gov/media/83271/download))
- **partly** `notes / propagation_notes`: Understated. B. cereus is risk group 2 and a common cause of food poisoning (vomiting and diarrhoea), with rare serious cases. Not on the EFSA QPS list. ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-31))

### 14. Bacillus coagulans (now Heyndrickxia coagulans)

Heyndrickxia coagulans (old names Bacillus / Weizmannia coagulans) is a risk group 1, EFSA QPS lactic-acid-making spore former used mainly as a human probiotic and animal feed additive. No crop, field or registered farm-input evidence was found, so the AMIS crop list, soil/compost uses and 'compost' origin are not supported. AMIS also mismatches Unique IS-2 with Sabinsa's LactoSpore (which is MTCC 5856).

ok 2 · partly 7 · wrong 2 · unsupported 10

- **wrong** `documentedCrops`: No crop evidence found. Plant growth claims are only list-level mentions in reviews. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC9775066/))
- **wrong** `source`: Type strain from evaporated milk; species first isolated from spoiled milk; found in foods. ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-1))
- **partly** `name / latin`: Old name. LPSN correct name: Heyndrickxia coagulans (synonyms Weizmannia coagulans, Bacillus coagulans). EFSA still lists it as Bacillus coagulans. ([source](https://lpsn.dsmz.de/species/bacillus-coagulans))
- **partly** `type / genus`: Bacterium; genus now Heyndrickxia. ([source](https://lpsn.dsmz.de/species/heyndrickxia-coagulans))
- **partly** `taxonomy`: LPSN order is Caryophanales; rest correct. ([source](https://lpsn.dsmz.de/species/heyndrickxia-coagulans))
- **partly** `benefits`: Lactic acid production and heat-stable probiotic spores are correct. Soil pH buffering not supported. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6025323/))
- **partly** `temp`: Type strain grows from 22 °C (30 °C in one source) to 55-60 °C; optimum 35-50 °C. Min 35 °C is too high. ([source](https://bacdive.dsmz.de/strain/654))
- **partly** `ph`: Optimum pH 5.5-6.5 (review); one strain grew at pH 4.5 at 65 °C. Max not found. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6025323/))
- **partly** `strains`: GBI-30, 6086 = GanedenBC30 (Ganeden, bought by Kerry 2017) is correct. ATCC 7050 is the type strain. Unique IS-2 is from Unique Biotech (India); LactoSpore is Sabinsa's MTCC 5856. All are human probiotics, not farm products. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC4771827/))

### 15. Paenibacillus polymyxa

P. polymyxa is a common risk group 1 soil bacterium with field-proven biocontrol in some strains. AMIS overstates nitrogen fixation: it is strain-dependent and its flagship strain E681 has no nif genes. The listed product Cerall is actually Pseudomonas chlororaphis MA342; no EU-approved P. polymyxa product was found.

ok 7 · partly 7 · wrong 2 · unsupported 5

- **wrong** `strains: E681`: E681 is a real research strain (Korea), biocontrol/growth-promoting, but its genome has no nitrogen-fixation genes. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC2976442/))
- **wrong** `strains: Pp-B34 / Cerall / Lantmännen BioAgri`: Cerall is Pseudomonas chlororaphis MA342. No P. polymyxa product is EU approved; strain Pp-B34 not found. ([source](https://aeru.herts.ac.uk/aeru/bpdb/Reports/1995.htm))
- **partly** `taxonomy`: LPSN now lists order Caryophanales (kingdom Bacillati). Rest correct. ([source](https://lpsn.dsmz.de/species/paenibacillus-polymyxa))
- **partly** `functions: nitrogen_fixation`: Species can fix N under low-oxygen conditions, but only some strains carry nif genes. AMIS strain E681 has no nif genes and cannot fix N. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3961195/))
- **partly** `benefits`: Polymyxin: yes. N fixation: strain-dependent. Gibberellin and soil structure: not confirmed in opened sources (E681 genome points to auxin, not gibberellin). ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC2976442/))
- **partly** `application`: Soil/root and seed use is published; no label for AMIS strains. Foliar use not checked. ([source](https://sitem.herts.ac.uk/aeru/bpdb/Reports/2468.htm))
- **partly** `documentedCrops`: Evidence found for pepper/chili (field), maize, cucumber, tomato (greenhouse). Other tropical crops not checked. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC5069919))
- **partly** `temp`: No growth at 10 °C; grows 22-45 °C; optimum 30 °C. ([source](https://bacdive.dsmz.de/strain/11487))
- **partly** `ph`: Optimum pH 7; grows at pH 5.6; pH 5 and max 8 not confirmed. ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/final-screening-assessment7.html))

### 16. Azotobacter chroococcum

AMIS's identity and taxonomy are correct, but its numbers (10–20 kg N/acre, temperature 20–40 °C, pH 6–8.5, survival days and shelf lives) have no source; the review figure is about 20 kg N/ha per year, and field gains are modest and variable. The 'Ac-1/Azotobacterin' strain entry could not be verified. No safety problem: risk group 1.

ok 9 · partly 5 · wrong 0 · unsupported 25

- **partly** `functions`: nitrogen fixation and phytohormones documented; 'pgpr' field effects variable ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7714982))
- **partly** `benefits`: N fixation and hormones documented; '10–20 kg N/acre' unsupported (review: about 20 kg N/ha/yr); alginate is mainly an A. vinelandii trait; soil moisture retention unsupported ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7714982))
- **partly** `application`: seed and soil treatment supported; fertigation not found in sources ([source](https://www.agri.goa.gov.in/Upload/Acts%20And%20Rules/Schedule%20III%20of%20FCO.pdf))
- **partly** `notes`: acid sensitivity is supported in general terms; 'loss of N fixation within 3 generations' unsupported ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7714982))
- **partly** `strains`: ATCC 9043 is the type strain (= DSM 2286, strain 43) – ok; 'Ac-1 / Azotobacterin' not verified ([source](https://bacdive.dsmz.de/strain/12736))

### 17. Azotobacter vinelandii

Name and taxonomy are correct and the organism is harmless (risk group 1). AMIS's long documentedCrops list (16 crops), temperature/pH ranges and shelf-life numbers are unsupported; only a rice study was found. In the strain list, DJ comes from strain UW and was sequenced by a US consortium (not a 'UC Berkeley' strain), and the type strain ATCC 478 is strain 16, not 'CA'.

ok 8 · partly 4 · wrong 1 · unsupported 28

- **partly** `documentedCrops`: only rice found (one study); the other 15 crops unsupported ([source](https://agris.fao.org/search/ar/records/65df05224c5aef494fdf0f44))
- **partly** `functions`: N fixation documented (mostly lab); pgpr field evidence thin ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC2704721))
- **partly** `benefits`: siderophores and high nitrogenase research use supported; antifungal metabolites unsupported; biofilm/alginate supported (alginate) ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC2704721))
- **partly** `carrier`: peat is a valid biofertiliser carrier in general; no A. vinelandii product found ([source](https://www.agri.goa.gov.in/Upload/Acts%20And%20Rules/Schedule%20III%20of%20FCO.pdf))
- **wrong** `strains`: DJ is derived from strain UW (genome by Setubal et al. 2009), not a UC Berkeley strain; type strain is strain 16 = ATCC 478 = DSM 2289, not 'CA' ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-2289))

### 18. Azospirillum brasilense

Name, taxonomy and core benefits (maize/wheat yield, root growth) are supported by field data. The strain list has errors: Az39 is now Azospirillum argentinense and its product is not called 'Nitrobacter' (a different bacterium), and HM053 is a Brazilian lab mutant of Sp7/FP2, not an 'Asian commercial isolate'. The temperature/pH numbers, the '20–40 kg N/acre' claim and most shelf-life data are unsupported.

ok 8 · partly 8 · wrong 0 · unsupported 25

- **partly** `paddy_niche`: root-associated and fixes N under low oxygen (supported); '1–5% O2' figure and transplant advice not checked ([source](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/600745/1/AtaxonomicstudyoftheSpirillumlipoferumgroup.pdf))
- **partly** `documentedCrops`: maize, wheat and rice supported; the other crops (cassava, dragon fruit, groundnut, okra, soybean co-inoculation etc.) not checked/unsupported ([source](https://link.springer.com/doi/10.1007/s11104-009-0262-0))
- **partly** `benefits`: associative N fixation, root growth, IAA supported; drought tolerance not checked ([source](https://www.scielo.br/j/rbcs/a/CdtxRfpzKD8Y7DxBmXQfYgf/?lang=en))
- **partly** `application`: seed inoculation supported; also in-furrow/foliar; root dipping and fertigation not found ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4710622/))
- **partly** `oxygen`: aerobic; microaerophilic only when fixing nitrogen ([source](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/600745/1/AtaxonomicstudyoftheSpirillumlipoferumgroup.pdf))
- **partly** `notes`: 'most studied PGPR' plausible; '20–40 kg N/acre in cereals' unsupported ([source](https://www.scielo.br/j/rbcs/a/CdtxRfpzKD8Y7DxBmXQfYgf/?lang=en))
- **partly** `strains`: Sp7 = ATCC 29145 type strain from Digitaria roots (ok). Az39 now A. argentinense, from INTA Argentina; product name 'Nitrobacter' wrong/unverified. HM053 is a Brazilian ammonium-excreting mutant of FP2 (Sp7), not an Asian isolate. ([source](https://www.scielo.br/j/bjb/a/XCGpSZkSG8BHSRdFK5fBxzR/?lang=en))
- **partly** `safety_warning`: risk group 1; a short note on rare clinical isolates (former 'Roseomonas fauriae') and dust hygiene is reasonable ([source](https://lpsn.dsmz.de/species/roseomonas-fauriae))

### 19. Azospirillum lipoferum

Name and taxonomy are correct and the organism is low-risk. The strain list is wrong: the type strain ATCC 29707 is Sp59b from wheat roots, not '4B' from Digitaria (4B is a separate rice strain). The 17-crop list and most numbers are unsupported; BacDive shows growth up to 41 °C, so AMIS's max of 40 °C and the note that its upper limit is lower than A. brasilense are not supported.

ok 11 · partly 3 · wrong 1 · unsupported 26

- **partly** `documentedCrops`: rice (and maize/wheat in mixtures) supported; fruit/vegetable crops unsupported ([source](https://annalsmicrobiology.biomedcentral.com/articles/10.1007/s13213-015-1154-6/tables/4))
- **partly** `benefits`: N fixation and hormones plausible for genus; nitrate reductase not checked ([source](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/600745/1/AtaxonomicstudyoftheSpirillumlipoferumgroup.pdf))
- **partly** `temp`: BacDive: growth 25–41 °C, none at 5 or 15 °C (so min 18 °C unsupported) ([source](https://bacdive.dsmz.de/pdf-view/137718))
- **wrong** `strains`: ATCC 29707 is type strain Sp59b, isolated from wheat roots in Brazil, not '4B' from Digitaria; SpBr17 not verified ([source](https://lpsn.dsmz.de/species/azospirillum-lipoferum))

### 20. Herbaspirillum seropedicae

Name and taxonomy are correct, but AMIS misses the rare human infections (bacteremia in very sick patients, cystic fibrosis isolates). The strain list is wrong: type strain Z67 came from rice roots, not sugarcane, and SmR1 is a streptomycin-resistant (not rifampicin) mutant of strain Z78. Field yield effects are mixed and most AMIS numbers (temp, pH, survival, shelf life) are unsupported.

ok 6 · partly 8 · wrong 2 · unsupported 25

- **partly** `paddy_niche`: endophyte in roots of rice and other grasses (ok); fixes N microaerobically; 'best at seedling stage' not checked ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3093359))
- **partly** `documentedCrops`: rice and maize trials found; sugarcane is a known host but no farm trial checked ([source](https://www.infoteca.cnptia.embrapa.br/infoteca/bitstream/doc/691455/1/062007contribui95009500uozilli.pdf))
- **partly** `functions`: N fixation supported; field PGPR effects mixed ([source](https://www.infoteca.cnptia.embrapa.br/infoteca/bitstream/doc/691455/1/062007contribui95009500uozilli.pdf))
- **partly** `benefits`: endophytic N fixation in grasses ok; cytokinin production not checked ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3093359))
- **partly** `application`: seed inoculation used in trials; ratoon application not found ([source](https://apct.sede.embrapa.br/pab/article/download/21219/13188/105853))
- **partly** `oxygen`: aerobic; microaerobic for N fixation ([source](https://www.redalyc.org/pdf/1802/180235588009.pdf))
- **wrong** `propagation_method`: grows aerobically in ordinary lab media (DSMZ media 428/830 at 28–30 °C); does not need anaerobic conditions ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-6445))
- **partly** `notes`: endophyte of grasses incl. rice and sugarcane (ok); 'only works inside plant tissue' overstated ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3093359))
- **partly** `strains`: Z67 = ATCC 35892 type strain (ok) but isolated from rice roots, not sugarcane; SmR1 is a spontaneous streptomycin-resistant mutant of Z78 (ATCC 35893), not rifampicin ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3093359))
- **wrong** `safety_warning`: warning needed: rare opportunistic bloodstream infections in immunocompromised/chronically ill patients and cystic fibrosis isolates ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6679464/))

### 21. Rhizobium leguminosarum

Name and taxonomy are correct and the organism is harmless, but AMIS gets the host crops wrong: R. leguminosarum nodulates pea, lentil, vetch, faba bean, clovers and common bean, not groundnut, soybean or cowpea. The strain list is also wrong: 3841 is a streptomycin-resistant mutant of field isolate 300 (not the type strain), and USDA 2370 is the type strain (= ATCC 10004), not a Nitragin product strain. Numbers such as 50–200 kg N/acre and the temperature range are unsupported.

ok 8 · partly 7 · wrong 2 · unsupported 23

- **wrong** `documentedCrops`: groundnut is nodulated by Bradyrhizobium, not R. leguminosarum; correct hosts: pea, lentil, vetch, faba bean, clovers, common bean ([source](https://animalrangeextension.montana.edu/forage/documents/legume%20inoculation.pdf))
- **partly** `functions`: N fixation and nodulation ok; 'pgpr' not checked ([source](https://biosolutions.novozymes.com/sites/default/files/field_media_document/2021-05/Cell-Tech%20PeaLentil%20Gran%20USA%20SpecLabel.pdf))
- **partly** `benefits`: symbiotic N fixation and nodulation ok; '50–200 kg N/acre' unsupported; LCO signals (Nod factors) are a known rhizobia trait but not checked here ([source](https://extension.colostate.edu/resource/legume-seed-inoculants))
- **partly** `application`: seed inoculation ok; in-furrow granular is the other main method; soil drench not standard ([source](https://extension.colostate.edu/resource/legume-seed-inoculants))
- **partly** `temp`: type strain grows 25–37 °C, not at 10 °C; AMIS min 15 / max 35 not supported ([source](https://bacdive.dsmz.de/strain/138443))
- **partly** `source`: soil and legume root nodules ([source](https://bacdive.dsmz.de/strain/138443))
- **partly** `storage_conditions`: keep cool and out of sunlight; refrigeration ideal ([source](https://extension.colostate.edu/resource/legume-seed-inoculants))
- **partly** `notes`: sun/heat kill inoculant and avoid fungicides (ok); 'within minutes' unsupported; host list 'soybean, groundnut, cowpea' is WRONG ([source](https://extension.colostate.edu/resource/legume-seed-inoculants))
- **wrong** `strains`: type strain is USDA 2370 = ATCC 10004 (from pea nodules); 3841 is a streptomycin-resistant derivative of field strain 300, not a type strain; no evidence USDA 2370 is a Nitragin product strain ([source](https://doi.org/10.1186/gb-2006-7-4-r34))

### 22. Bradyrhizobium japonicum

Identity and host (soybean) are correct and the organism is harmless. The strain list is outdated: USDA 110 is not the type strain (that is USDA 6 = ATCC 10324) and is now classed as B. diazoefficiens; 532C and the Masterfix product could not be verified. Big N numbers (200–300 kg N/acre, 'most efficient N-fixer known') and the temperature/pH values are unsupported; family is now Nitrobacteraceae.

ok 10 · partly 6 · wrong 1 · unsupported 24

- **partly** `taxonomy`: family now Nitrobacteraceae in LPSN (Bradyrhizobiaceae is older usage) ([source](https://lpsn.dsmz.de/species/bradyrhizobium-japonicum))
- **partly** `benefits`: soybean nodulation and slow growth ok; '200+ kg N/acre' unsupported ([source](https://bacdive.dsmz.de/strain/1805))
- **partly** `application`: seed inoculation ok; in-furrow liquid/granular also used ([source](https://biosolutions.novozymes.com/sites/default/files/field_media_document/2021-05/Cell-Tech%20Soybean%20liquid%20USA%20SpecLabel.pdf))
- **partly** `temp`: type strain grows at 25–30 °C, not at 37 °C; min 15 / max 35 unsupported ([source](https://bacdive.dsmz.de/strain/1805))
- **partly** `source`: soil and soybean root nodules ([source](https://bacdive.dsmz.de/strain/1805))
- **partly** `notes`: shade, plant within 24 h, avoid N fertiliser – supported; 'most efficient N-fixer known – up to 300 kg N/acre' and 'most critical in Malaysian soybean' unsupported ([source](https://extension.colostate.edu/resource/legume-seed-inoculants))
- **wrong** `strains`: type strain is USDA 6 = ATCC 10324; USDA 110 is now B. diazoefficiens type strain; SEMIA 5079 = CPAC 15 B. japonicum used in Brazil (ok); 532C and 'Masterfix Soja' not verified ([source](https://lpsn.dsmz.de/species/bradyrhizobium-diazoefficiens))

### 23. Pseudomonas fluorescens

AMIS's core picture (cool-loving aerobic Gram-negative rod used for biocontrol) is broadly right, and BlightBan A506 is real. But two of its three example strains now belong to other species (Pf-5 = P. protegens, WCS417 = P. simiae), 2,4-DAPG is mainly a P. protegens trait, the crop list is mostly unsupported, and nearly all numeric handling fields have no source.

ok 8 · partly 7 · wrong 0 · unsupported 25

- **partly** `documentedCrops`: Documented: pear, apple, almond, peach, strawberry (A506), rice (Pf1). Most AMIS tropical crops (durian, soursop, jackfruit, rubber, lemongrass...) not checked/unsupported; AMIS misses rice and pome fruit ([source](https://regulations.justia.com/regulations/fedreg/2009/09/30/E9-23217.html))
- **partly** `functions`: Biocontrol/antifungal supported (product + field); 'phosphate' and general 'pgpr' only lab-level for some strains, not checked in depth ([source](https://agris.fao.org/search/en/records/64775e18f2e6fe92b366f0ae))
- **partly** `benefits`: 2,4-DAPG is made by some strains, mainly those now called P. protegens; siderophore (pyoverdine) is a species trait; ISR shown for WCS417 (now P. simiae); P solubilisation not checked ([source](https://gbif.org/species/165734881))
- **partly** `temp`: Type strain grows 5–30 °C, not at 37 °C (BacDive); optimum 20 °C not supported (cultured at 28–30 °C) ([source](https://bacdive.dsmz.de/strain/12851))
- **partly** `source`: Soil, water and plant surfaces; type strain from water ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-50090))
- **partly** `notes`: Cool-climate claim is roughly right (no growth at 37 °C for type strain), but 'survives only hours' in Malaysia and 'optimum 20 °C' have no source ([source](https://bacdive.dsmz.de/strain/12851))
- **partly** `strains`: Pf-5 (ATCC BAA-477) is now Pseudomonas protegens; WCS417r is now Pseudomonas simiae; A506 = BlightBan A506 by Nufarm is correct ([source](https://bmcgenomics.biomedcentral.com/track/pdf/10.1186/s12864-015-1632-z))

### 24. Pseudomonas putida

AMIS has the basic biology right (aerobic Gram-negative rod, PGPR and pollutant degrader) but gives no safety warning although the type strain is TRBA risk group 2 and occasional hospital infections occur. Its reference strain KT2440 is now Pseudomonas alloputida, no registered farm product was found, the crop list is unsupported, and the temperature numbers do not match the type-strain data.

ok 6 · partly 4 · wrong 1 · unsupported 29

- **partly** `functions`: pgpr (lab) and bioremediation (lab) supported; biocontrol and phosphate not checked; no field/product evidence found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC124051))
- **partly** `benefits`: Pyoverdine siderophore and pollutant degradation are known traits; organic P mineralisation and heavy-metal tolerance not checked ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC124051))
- **partly** `temp`: Type strain grows at 25–37 °C, not at 5–10 °C (BacDive); AMIS min 8 °C not supported for type strain; sources disagree on max ([source](https://bacdive.dsmz.de/strain/12871))
- **partly** `strains`: KT2440 = ATCC 47054 is correct but the strain is now Pseudomonas alloputida; GR12-2 is a Glick-lab ACC deaminase strain (correct) ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-6125))
- **wrong** `safety_warning`: A caution is needed: type strain is TRBA risk group 2 and rare hospital infections occur ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-291))

### 25. Gluconacetobacter diazotrophicus

Identity is correct and the organism is low-risk. The strain list is muddled: BR 11281 is the same strain as the type strain PAl 5 (Embrapa collection number), not a separate 'SEMIA' strain. Sugarcane focus and sett treatment are supported; temperature, pH, phosphate solubilisation and survival/shelf-life values are unsupported, and the AMIS 'xylem' location is only part of the story (also roots, stems and leaves).

ok 8 · partly 5 · wrong 1 · unsupported 26

- **partly** `taxonomy`: LPSN order Rhodospirillales (AMIS 'Acetobacterales' is a newer proposal); family Acetobacteraceae ok ([source](https://lpsn.dsmz.de/species/gluconacetobacter-diazotrophicus))
- **partly** `functions`: N fixation/growth promotion supported; phosphate solubilisation not checked ([source](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/1077519/1/Yieldofsugarcane.pdf))
- **partly** `benefits`: endophytic N fixation and sugarcane focus ok; gluconic-acid P solubilisation and IAA not checked ([source](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/1077519/1/Yieldofsugarcane.pdf))
- **partly** `application`: sett treatment (dip) supported; ratoon drench not found ([source](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/1077519/1/Yieldofsugarcane.pdf))
- **partly** `notes`: lives in sugarcane tissue incl. roots (type strain from roots); 'farm propagation not possible' unsupported ([source](https://bacdive.dsmz.de/strain/40))
- **wrong** `strains`: PAl 5 = ATCC 49037 type strain, from sugarcane roots, Alagoas, Brazil (ok); BR 11281 is the same strain (Embrapa number), not a separate SEMIA strain ([source](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/1077519/1/Yieldofsugarcane.pdf))

### 26. Glomus intraradices (now Rhizophagus irregularis)

AMIS's identity is outdated: the strains it lists are Rhizophagus irregularis, not true Glomus intraradices (its own synonym field says so). The fermentation field is impossible for an obligate symbiont and contradicts its own propagation note, and 'cannot be propagated' is wrong because on-farm host-plant multiplication is documented. Temperature/pH, shelf-life and resistance numbers have no source; safety is low risk but powder dust/allergy warning from the label is missing.

ok 8 · partly 12 · wrong 4 · unsupported 16

- **wrong** `fermentation`: AMF are obligate symbionts and cannot be fermented on grain or broth. Inoculum is produced on living host plants (pot culture, e.g. bahiagrass in compost:vermiculite) or in root-organ culture. AMIS's own propagation note contradicts this field. ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `propagation_method`: Correct that a living host plant is needed. But farmers CAN multiply AMF on-farm with host plants (Douds/Rodale method: bahiagrass in 1:4 compost:vermiculite, ready next season). ([source](https://rodaleinstitute.org/science/articles/quick-and-easy-guide-on-farm-production-of-arbuscular-mycorrhizal-fungus-inoculum/))
- **wrong** `propagation_difficulty`: Not impossible: on-farm production with a host plant is documented (USDA/SARE, Rodale); it is slow (one season). ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `propagation_category`: Commercial products are ready to use; on-farm host-plant multiplication is also possible. ([source](https://rodaleinstitute.org/science/articles/quick-and-easy-guide-on-farm-production-of-arbuscular-mycorrhizal-fungus-inoculum/))
- **partly** `carrier`: Carriers vary by product (e.g. granular clay, peat powder); vermiculite is used in on-farm pot culture ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `storage_conditions`: Label (R. irregularis product): store cool and dry, do not freeze, not above 35°C, avoid temperature swings ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `avoid_with`: Plausible but not species-specific in sources found; label refers to a manufacturer list of compatible pesticides ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `pesticide_compat`: Over-stated: product label lists compatible pesticides rather than 'avoid all' ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `benefits`: Better nutrient (P) and water uptake supported by label; 'P uptake 100x' unsupported (no source found); Zn/Cu not checked. ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `strains`: DAOM 197198 is real (R. irregularis, genome-sequenced, sold commercially for ~20 years) but no source ties it to MycoApply. MUCL 41833 is a real research strain; no source links it to a product. AGTIV labels do not name a strain. No source found for 'WM 1' or for Rootgrow's species. ([source](https://www.pubmed.gov/19496945/))
- **partly** `notes`: Obligate symbiont and 'most widely used AMF' are supported (R. irregularis = 39% of commercial products). 'Do not attempt propagation' is wrong: on-farm host-plant production works. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC9254352))
- **partly** `type`: Fungus; more precisely an arbuscular mycorrhizal fungus (Glomeromycota)
- **partly** `safety_warning`: No infection risk, but a dust/allergy warning is appropriate for powdered inoculum (label) ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **wrong** `latin`: Commercial/model strains are Rhizophagus irregularis; true R. intraradices is a different species ([source](https://www.pubmed.gov/19496945/))
- **wrong** `genus`: Rhizophagus ([source](https://invam.ku.edu/irregularis))
- **partly** `application`: Labels: in-furrow, mixed into growing media, planting hole in contact with roots; 'nursery drench' and 'seed coating' not on the labels found (seed mixing is) ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))

### 27. Glomus mosseae (now Funneliformis mosseae)

AMIS uses the old genus Glomus (now Funneliformis mosseae, which its synonym field notes). Salt-stress help is supported only by greenhouse tomato studies; the long tropical crop list, temperature/pH numbers, the strain 'IMA1' and all shelf-life numbers are unsupported, and the fermentation field (sorghum grain) is impossible for an obligate symbiont.

ok 8 · partly 13 · wrong 4 · unsupported 16

- **wrong** `fermentation`: AMF are obligate symbionts and cannot be fermented on grain or broth. Inoculum is produced on living host plants (pot culture, e.g. bahiagrass in compost:vermiculite) or in root-organ culture. AMIS's own propagation note contradicts this field. ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `propagation_method`: Correct that a living host plant is needed. But farmers CAN multiply AMF on-farm with host plants (Douds/Rodale method: bahiagrass in 1:4 compost:vermiculite, ready next season). ([source](https://rodaleinstitute.org/science/articles/quick-and-easy-guide-on-farm-production-of-arbuscular-mycorrhizal-fungus-inoculum/))
- **wrong** `propagation_difficulty`: Not impossible: on-farm production with a host plant is documented (USDA/SARE, Rodale); it is slow (one season). ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `propagation_category`: Commercial products are ready to use; on-farm host-plant multiplication is also possible. ([source](https://rodaleinstitute.org/science/articles/quick-and-easy-guide-on-farm-production-of-arbuscular-mycorrhizal-fungus-inoculum/))
- **partly** `carrier`: Carriers vary by product (e.g. granular clay, peat powder); vermiculite is used in on-farm pot culture ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `storage_conditions`: Label (R. irregularis product): store cool and dry, do not freeze, not above 35°C, avoid temperature swings ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `avoid_with`: Plausible but not species-specific in sources found; label refers to a manufacturer list of compatible pesticides ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `pesticide_compat`: Over-stated: product label lists compatible pesticides rather than 'avoid all' ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `benefits`: P uptake and salinity tolerance supported in greenhouse tomato; soil aggregation and water-use efficiency not checked (no source found) ([source](https://link.springer.com/doi/10.1007/s005720000055))
- **partly** `strains`: BEG12 is real: the ex-epitype Rothamsted culture of F. mosseae (not specifically a salinity reference). Aegis contains F. mosseae, but no source names strain 'IMA1'. ([source](https://invam.ku.edu/glomeraceae-funneliformis))
- **partly** `notes`: Salt-stress benefit has greenhouse support (tomato); 'avoid fungicide 4 weeks' and coastal claims unsupported ([source](https://link.springer.com/doi/10.1007/s005720000055))
- **partly** `type`: Fungus; more precisely an arbuscular mycorrhizal fungus (Glomeromycota)
- **partly** `safety_warning`: No infection risk, but a dust/allergy warning is appropriate for powdered inoculum (label) ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **wrong** `latin`: Funneliformis mosseae (old name) ([source](https://en.wikipedia.org/wiki/Funneliformis))
- **wrong** `genus`: Funneliformis ([source](https://invam.ku.edu/glomeraceae-funneliformis))
- **partly** `salt_resistance(benefit)`: Greenhouse evidence of improved plant salt tolerance; 'high' rating itself unsourced ([source](https://link.springer.com/doi/10.1007/s005720000055))
- **partly** `application`: Soil/media incorporation supported by products; root dip not found ([source](https://www.hello-nature.com/fr/wp-content/uploads/sites/3/2021/01/Aegis_micro-granule_TDS_FR.pdf))

### 28. Gigaspora margarita

Name and family are correct and 'large spores' is right (260–400 µm). But no commercial product or farm trial was found, so the tropical crop list, durian/Malaysia notes, strains DAOM 187834 and 'CUT', and all numeric fields are unsupported; the fermentation field is impossible for an obligate symbiont.

ok 10 · partly 9 · wrong 2 · unsupported 19

- **wrong** `fermentation`: AMF are obligate symbionts and cannot be fermented on grain or broth. Inoculum is produced on living host plants (pot culture, e.g. bahiagrass in compost:vermiculite) or in root-organ culture. AMIS's own propagation note contradicts this field. ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `propagation_method`: Correct that a living host plant is needed. But farmers CAN multiply AMF on-farm with host plants (Douds/Rodale method: bahiagrass in 1:4 compost:vermiculite, ready next season). ([source](https://rodaleinstitute.org/science/articles/quick-and-easy-guide-on-farm-production-of-arbuscular-mycorrhizal-fungus-inoculum/))
- **wrong** `propagation_difficulty`: Not impossible: on-farm production with a host plant is documented (USDA/SARE, Rodale); it is slow (one season). ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `propagation_category`: Commercial products are ready to use; on-farm host-plant multiplication is also possible. ([source](https://rodaleinstitute.org/science/articles/quick-and-easy-guide-on-farm-production-of-arbuscular-mycorrhizal-fungus-inoculum/))
- **partly** `carrier`: Carriers vary by product (e.g. granular clay, peat powder); vermiculite is used in on-farm pot culture ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `storage_conditions`: Label (R. irregularis product): store cool and dry, do not freeze, not above 35°C, avoid temperature swings ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `avoid_with`: Plausible but not species-specific in sources found; label refers to a manufacturer list of compatible pesticides ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `pesticide_compat`: Over-stated: product label lists compatible pesticides rather than 'avoid all' ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `benefits`: Large spores: correct. Tropical adaptation, micronutrient uptake, carbon cycling: no source found ([source](https://invam.ku.edu/margarita))
- **partly** `type`: Fungus; more precisely an arbuscular mycorrhizal fungus (Glomeromycota)
- **partly** `safety_warning`: No infection risk, but a dust/allergy warning is appropriate for powdered inoculum (label) ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))

### 29. Scutellospora calospora

Name and family are correct, but the record's main selling point (acid/aluminium-tolerant tropical specialist) has no species-level source, no product exists, and the crop list and numbers are unsupported. Strain WUM 12(2) is real but comes from Badgingarra, WA and did not help clover growth; the fermentation field is impossible for an obligate symbiont.

ok 10 · partly 9 · wrong 2 · unsupported 19

- **wrong** `fermentation`: AMF are obligate symbionts and cannot be fermented on grain or broth. Inoculum is produced on living host plants (pot culture, e.g. bahiagrass in compost:vermiculite) or in root-organ culture. AMIS's own propagation note contradicts this field. ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `propagation_method`: Correct that a living host plant is needed. But farmers CAN multiply AMF on-farm with host plants (Douds/Rodale method: bahiagrass in 1:4 compost:vermiculite, ready next season). ([source](https://rodaleinstitute.org/science/articles/quick-and-easy-guide-on-farm-production-of-arbuscular-mycorrhizal-fungus-inoculum/))
- **wrong** `propagation_difficulty`: Not impossible: on-farm production with a host plant is documented (USDA/SARE, Rodale); it is slow (one season). ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `propagation_category`: Commercial products are ready to use; on-farm host-plant multiplication is also possible. ([source](https://rodaleinstitute.org/science/articles/quick-and-easy-guide-on-farm-production-of-arbuscular-mycorrhizal-fungus-inoculum/))
- **partly** `carrier`: Carriers vary by product (e.g. granular clay, peat powder); vermiculite is used in on-farm pot culture ([source](https://projects.sare.org/project-reports/lne03-179/))
- **partly** `storage_conditions`: Label (R. irregularis product): store cool and dry, do not freeze, not above 35°C, avoid temperature swings ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `avoid_with`: Plausible but not species-specific in sources found; label refers to a manufacturer list of compatible pesticides ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `pesticide_compat`: Over-stated: product label lists compatible pesticides rather than 'avoid all' ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))
- **partly** `strains`: WUM 12(2) is real (UWA isolate from Badgingarra, WA; INVAM AU222 — it did not promote clover growth; AMIS says 'jarrah forest', unconfirmed). No source found for BEG17 as S. calospora. ([source](https://invam.ku.edu/au222))
- **partly** `type`: Fungus; more precisely an arbuscular mycorrhizal fungus (Glomeromycota)
- **partly** `safety_warning`: No infection risk, but a dust/allergy warning is appropriate for powdered inoculum (label) ([source](https://www.pthorticulture.com/sites/ptgc_pro/files/2025-10/agtiv-reach-g-label.pdf))

### 30. Pseudomonas aeruginosa

AMIS does warn that this is a BSL-2 opportunistic pathogen, which is correct, but it still presents it as a usable soil product and lists ATCC 9721 as a 'non-pathogenic agricultural strain', which is wrong. No registered farm product exists; the record should say not to use it. Temperature and pH limits are slightly off and the numeric handling fields have no source.

ok 7 · partly 7 · wrong 1 · unsupported 24

- **partly** `functions`: Biocontrol shown in pot tests for 7NSK2; phosphate not checked; no field/product evidence ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC1388800))
- **partly** `benefits`: Siderophores (pyoverdine, pyochelin) and pyocyanin real for 7NSK2, but pyocyanin is also a virulence factor; Rhizoctonia suppression not checked ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC1388800))
- **partly** `application`: No registered use; research seed/soil inoculation only ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC1388800))
- **partly** `safety_warning`: Warning is right to flag BSL-2 risk, but it implies registered products exist and that soil use is acceptable; none was found, so the advice should be: do not use ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-50071))
- **partly** `temp`: min about 7–10 °C (not 15), opt 37, max 44–45 °C (not 42) ([source](https://bacdive.dsmz.de/strain/12800))
- **partly** `ph`: BacDive: pH 5–9 (AMIS min 4.5 unsupported) ([source](https://bacdive.dsmz.de/strain/12800))
- **partly** `notes`: Safety caution correct; 'industrial grade' and professional soil use unsupported ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-50071))
- **wrong** `strains`: ATCC 9721 is NOT a 'non-pathogenic agricultural strain': it is a BSL-2 quality-control strain originally deposited as P. fluorescens. 7NSK2 (Ghent, Höfte lab) is correct ([source](https://www.atcc.org/products/9721))

### 31. Streptomyces griseus

Identity, oxygen and soil origin are correct and the taxonomy is close (order is now Kitasatosporales). The crop list, compost uses, pH range and all shelf-life/fermentation/propagation numbers have no source, and no commercial S. griseus product was found. The strain list is wrong: NRRL B-2682 is just another number for the type strain ATCC 23345.

ok 5 · partly 7 · wrong 1 · unsupported 28

- **partly** `type`: Bacterium, but specifically a filamentous actinomycete ([source](https://bacdive.dsmz.de/strain/16229))
- **partly** `taxonomy`: LPSN now places Streptomycetaceae in order Kitasatosporales (not Streptomycetales); phylum/class/family correct ([source](https://lpsn.dsmz.de/family/streptomycetaceae))
- **partly** `functions`: antifungal/biocontrol: supported (field trial on bean, lab chitinase); compost_activator: unsupported ([source](https://doi.org/10.1186/s41938-022-00612-9))
- **partly** `benefits`: Streptomycin production and chitinase production: true (lab/industrial); 'broad-spectrum antibiosis' in soil not shown in farm trials; 'soil actinomycete': true ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC178299))
- **partly** `temp`: Growth 10-37 °C (no growth at 41 °C); no published optimum found (28 °C is the routine culture temperature) ([source](https://bacdive.dsmz.de/strain/16229))
- **partly** `notes`: Geosmin (earthy smell) is a general Streptomyces trait but no source was checked here linking it to S. griseus activity in farm products; 'soil-only application' is not a label rule (no product exists)
- **wrong** `strains`: ATCC 23345 is the type strain (ok). NRRL B-2682 is the SAME type strain (another collection number), not a separate 'high chitinase' USDA strain; the documented chitinase strain is HUT6037 ([source](https://bacdive.dsmz.de/strain/16229))
- **partly** `safety_warning`: No strong warning needed (risk group 1), but a dust-inhalation note is sensible; BacDive notes rare human/animal cases ([source](https://bacdive.dsmz.de/strain/16229))

### 32. Streptomyces lydicus

Product and strain WYEC 108 (Actinovate) are correct, and the uses (seed treatment, soil drench) are on the label. The 'candicidin' claim is wrong (candicidin comes from S. griseus; S. lydicus makes natamycin and others), the 'mycorrhiza helper' claim is unsupported (it helps Rhizobium nodulation in lab tests), and the shelf life is overstated: the label expiry is 12 months. AMIS also misses the label's respirator/sensitisation advice.

ok 9 · partly 10 · wrong 3 · unsupported 18

- **partly** `type`: Bacterium, specifically a filamentous actinomycete ([source](https://bacdive.dsmz.de/strain/15391))
- **partly** `documentedCrops`: Label covers many crop groups incl. tropical fruit, cucurbits, fruiting vegetables, citrus; 'corn/maize' fits cereal grains. Specific items like lemongrass, soursop not checked by name ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000524-00641-20181113.pdf))
- **partly** `taxonomy`: Order now Kitasatosporales in LPSN; rest correct ([source](https://lpsn.dsmz.de/family/streptomycetaceae))
- **partly** `functions`: antifungal/biocontrol: ok (registered product); root colonisation: ok (lab); mycorrhizal: unsupported (documented helper effect is on Rhizobium nodules, not mycorrhiza) ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC127534))
- **wrong** `benefits`: 'Candicidin production': no source; candicidin is an S. griseus antibiotic. S. lydicus strains produce natamycin, actithiazic acid, lydimycin, streptolydigin. 'Mycorrhiza helper': unsupported (it is a nodulation helper). 'Root zone colonisation': ok ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC5567329))
- **partly** `application`: Seed treatment and soil drench are on label; label also has foliar spray and chemigation ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000524-00641-20181113.pdf))
- **wrong** `shelf_life`: Label: 'not for sale or use after' 12 months from manufacture (powder), not 18-28 months ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000524-00641-20181113.pdf))
- **wrong** `shelf_life_temps`: No source; label expiry is 12 months under 4-25 °C storage ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000524-00641-20181113.pdf))
- **partly** `avoid_with`: AMIS lists nothing; label says avoid chlorinated water, quaternary ammonia, hydrogen peroxide, and soil fumigants until dissipated ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000524-00641-20181113.pdf))
- **partly** `pesticide_compat`: Label says it may be tank-mixed with many chemical fungicides, insecticides and fertilisers, but not with chlorinated water, quaternary ammonia or hydrogen peroxide ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000524-00641-20181113.pdf))
- **partly** `notes`: Actinovate is a registered product (ok). 'Candicidin production is constitutive' and 'use as companion with AMF' are unsupported ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000524-00641-20181113.pdf))
- **partly** `strains`: WYEC 108 / Actinovate: ok (EPA registered, label in 2018 under Monsanto). ATCC 25470 is the type strain (ok) but 'candicidin producer reference' is unsupported ([source](https://www.dsmz.de/catalogues/details/culture/DSM-40461.html))
- **partly** `safety_warning`: Low risk (RG1), but the label requires a dust respirator for mixers/applicators due to possible allergic sensitisation; AMIS gives no such warning ([source](https://www3.epa.gov/pesticides/chem_search/ppls/000524-00641-20181113.pdf))

### 33. Streptomyces viridosporus

Lignin degradation by strain T7A is well documented, but only in the lab; no product, compost trial or crop use was found, so the crop list, compost roles and farm-propagation advice are unsupported. The strain list is wrong: the type strain is ATCC 27479 (DSM 40243), not ATCC 31267, and T7A came from the University of Idaho, not Georgia. The type strain grows up to 45 °C, above AMIS's 40 °C max.

ok 5 · partly 6 · wrong 1 · unsupported 29

- **partly** `type`: Bacterium, specifically an actinomycete
- **partly** `taxonomy`: Order now Kitasatosporales in LPSN ([source](https://lpsn.dsmz.de/family/streptomycetaceae))
- **partly** `functions`: Lignocellulose degradation supports a composting potential (lab only); antifungal: no source found; compost_activator: no compost trial found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3703594))
- **partly** `benefits`: Lignocellulose degradation: ok (lab). Humus formation and soil organic matter mineralisation: not shown in soil/compost (APPL is a lignin breakdown product in culture) ([source](https://www.osti.gov/biblio/5095423))
- **partly** `temp`: Type strain grows at 25-45 °C, not at 10 °C; AMIS max 40 °C is too low ([source](https://bacdive.dsmz.de/strain/16126))
- **partly** `source`: Soil actinomycete; no source found for compost as its source ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3703594))
- **wrong** `strains`: T7A (ATCC 39115) is real, but was deposited by the University of Idaho (Crawford lab), not University of Georgia. The type strain is DSM 40243 = ATCC 27479, not ATCC 31267 (sources: ATCC 39115 page https://www.atcc.org/products/39115 for depositor; BacDive for type strain) ([source](https://bacdive.dsmz.de/strain/16126))

### 34. Lactobacillus plantarum (now Lactiplantibacillus plantarum)

Basic biology (Gram-positive, facultative, lactic acid producer) is right, but the name is outdated (now Lactiplantibacillus plantarum). The key error is the claim that rice-wash + milk 'LAB serum' produces L. plantarum: a University of Hawai'i study found no Lactobacillus and several opportunistic pathogens in this ferment. Crop list, survival, shelf-life and resistance numbers have no source; documented biocontrol is on pear, apple, kiwi, tomato and pepper, not the tropical crops listed.

ok 4 · partly 10 · wrong 2 · unsupported 8

- **partly** `name/latin/genus`: Now Lactiplantibacillus plantarum (Zheng et al. 2020); old name is a synonym ([source](https://pubmed.ncbi.nlm.nih.gov/32293557/))
- **partly** `functions`: Biocontrol supported (field/greenhouse, specific strains); PGPR only greenhouse/pot evidence; compost activator no source found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6334523/))
- **partly** `benefits`: Lactic acid/organic acid production and pathogen suppression ok; EM component is claimed by EM literature but EMRO does not publish strain lists ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC9880282/))
- **partly** `application`: Foliar/flower spray used in trials; 'LAB serum' does not reliably contain L. plantarum (UH SA-23) ([source](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-23.pdf))
- **partly** `temp`: About 12–40 °C (some strains to 45 °C); optimum ~30–37 °C ([source](https://bacdive.dsmz.de/strain/6629))
- **partly** `ph`: Estimated growth pH 3.4–8.8; tolerates lower pH than AMIS min ([source](https://en.wikipedia.org/wiki/Lactiplantibacillus_plantarum))
- **partly** `source`: Plants, fermented foods, silage, guts; compost not typical habitat ([source](https://en.wikipedia.org/wiki/Lactiplantibacillus_plantarum))
- **wrong** `activation_method / propagation_method`: A UH study (SA-23, 2023) sequenced isolates from rice-water+milk ferment: LAB found were Lactococcus lactis, Leuconostoc mesenteroides, Enterococcus italicus; no Lactobacillus; many opportunistic pathogens (Acinetobacter baumannii, Serratia, Klebsiella, Bacillus cereus) ([source](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-23.pdf))
- **partly** `propagation_category / propagation_difficulty / propagation_gram_type`: Gram-positive is correct; pure L. plantarum cannot be made on farm by the LAB serum method ([source](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-23.pdf))
- **partly** `strains`: WCFS1 is genome-sequenced but NOT the type strain (type = ATCC 14917/DSM 20174); 299v is a human probiotic, not a farm strain; 'EM-Lp1' no source found ([source](https://bacdive.dsmz.de/strain/6629))
- **wrong** `notes`: KNF uses LAB serum, but the serum is a mixed culture without proven L. plantarum (UH SA-23) ([source](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-23.pdf))
- **partly** `safety_warning`: Pure organism is QPS/risk group 1, no warning needed; but a hygiene warning is needed for home-made LAB serum (opportunistic pathogens found) ([source](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-23.pdf))

### 35. Lactobacillus acidophilus

Taxonomy, temperature and Gram reaction are about right, but almost all farm content is unsupported: L. acidophilus is a gut/dairy probiotic with no crop trials found, and its habitat is the gut, not compost. The claim that it forms in rice-wash + milk LAB serum is not supported (UH study found no Lactobacillus); the crop list, survival and shelf-life numbers have no source.

ok 5 · partly 6 · wrong 2 · unsupported 10

- **partly** `benefits`: Produces lactic acid (ok); 'pathogen displacement' known in the gut, not soil; soil acidification control no source found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC9668099/))
- **partly** `ph`: Optimum 5.5–6.0 (ok); min/max not found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC9668099/))
- **partly** `oxygen`: Microaerophilic/anaerobic preference; type strain cultured anaerobically ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC9668099/))
- **wrong** `source`: Human/animal gut and dairy, not compost ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC9668099/))
- **partly** `drying_method / carrier`: Probiotic cultures are freeze-dried; molasses carrier no source found
- **wrong** `activation_method / propagation_method`: Unlikely: it does not grow below ~20 °C and prefers anaerobic gut conditions; UH SA-23 found no Lactobacillus in rice-water+milk ferment ([source](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-23.pdf))
- **partly** `propagation_category / difficulty / gram_type`: Gram-positive ok; farm propagation not supported ([source](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-23.pdf))
- **partly** `strains`: NCFM is a real, genome-sequenced commercial probiotic strain; La-5 is a Chr. Hansen dairy strain, but its use in EM ferments: no source found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC554803))

### 36. Rhodopseudomonas palustris

This is one of the better-supported records: R. palustris is a real metabolically versatile PNSB with genuine field evidence on rice, and PSB farm multiplication in molasses is widely practised. The main mismatch is the crop list - the evidence is for rice (which AMIS omits), while the listed fruit crops are unsupported. Nitrogen fixation is a real trait but its contribution in paddy water may be limited, and the temperature/pH/shelf-life numbers are unsourced.

ok 9 · partly 7 · wrong 0 · unsupported 24

- **partly** `documentedCrops`: Rice has strong field evidence; AMIS lists only fruit crops (dragon fruit, durian, mango, pomelo etc.) and omits rice - the listed crops are unsupported ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9614608/))
- **partly** `functions`: photosynthetic: ok; pgpr: ok (field/greenhouse); nitrogen_fixation: partly (genetic capacity real, but contribution in paddy water may be limited); phosphate/phytohormone: plausible, strain-dependent ([source](https://iob.ntu.edu.tw/uploads/journal_paper_file/journal_file/621600911d41c80a030001f6/Lee_et_al._microorganisms-09-02453-v2.pdf))
- **partly** `benefits`: Photosynthetic N fixation, PNSB class, 5-ALA production, growth factor synthesis - all are documented traits of the species; soil carbon cycling plausible ([source](https://iob.ntu.edu.tw/uploads/journal_paper_file/journal_file/621600911d41c80a030001f6/Lee_et_al._microorganisms-09-02453-v2.pdf))
- **partly** `propagation_category`: Farm multiplication of PSB in molasses water is widely practised in SE Asia, so 'farm_propagate' is realistic, though species purity is not assured ([source](https://iob.ntu.edu.tw/uploads/journal_paper_file/journal_file/621600911d41c80a030001f6/Lee_et_al._microorganisms-09-02453-v2.pdf))
- **partly** `avoid_with`: Copper/broad-spectrum fungicides harming it is plausible but not specifically sourced
- **partly** `notes`: Colour change (pink/purple) indicating active PSB culture is a real practical indicator; the detailed dilution ratios are not sourced ([source](https://iob.ntu.edu.tw/uploads/journal_paper_file/journal_file/621600911d41c80a030001f6/Lee_et_al._microorganisms-09-02453-v2.pdf))
- **partly** `strains`: CGA009 (ATCC BAA-98) is a real genome-sequenced strain (a derivative, not the type strain). PS3 is a documented SE Asian agricultural PNSB strain (ok) ([source](https://www.atcc.org/products/baa-98))

### 37. Rhodobacter sphaeroides (now Cereibacter sphaeroides (van Niel 1944) Hordt et al. 2020)

The biggest error is the name: Rhodobacter sphaeroides was reclassified as Cereibacter sphaeroides (Hordt et al. 2020), so the genus is outdated. The species is a real, low-risk PNSB with documented lab/biotech traits (N fixation, 5-ALA, CoQ10, hydrogen production) and is used in PSB/EM products, but no crop field trial was found for it specifically, so the 17-crop list and the application claims are unsupported. Temperature, pH and shelf-life numbers are unsourced.

ok 6 · partly 7 · wrong 1 · unsupported 26

- **partly** `latin`: Valid as a synonym; the current accepted name is Cereibacter sphaeroides (Hordt et al. 2020) ([source](https://lpsn.dsmz.de/species/cereibacter-sphaeroides))
- **wrong** `genus`: Genus is now Cereibacter, not Rhodobacter (reclassified 2020) ([source](https://lpsn.dsmz.de/species/cereibacter-sphaeroides))
- **partly** `functions`: photosynthetic: ok; nitrogen_fixation: real genetic capacity; pgpr/phytohormone: plausible as a PNSB but species-specific crop evidence not found ([source](https://wikiwand.com/EN/Rhodobacter_sphaeroides))
- **partly** `benefits`: Hydrogen production, N fixation, 5-ALA and CoQ10, photobioreactor cultivation - all are documented laboratory/biotech traits of the species ([source](https://wikiwand.com/EN/Rhodobacter_sphaeroides))
- **partly** `propagation_category`: Farm PSB multiplication in molasses is practised (as for R. palustris); species purity not assured
- **partly** `avoid_with`: Copper/fungicide harm plausible but not specifically sourced
- **partly** `source`: Freshwater/mud/sediment; AMIS 'aquatic' is reasonable ([source](https://bacdive.dsmz.de/strain/13813))
- **partly** `notes`: 'Often co-cultured with Rhodopseudomonas in PSB products' and 'EM-II component' are plausible PNSB uses; growth-regulator production is a real trait ([source](https://wikiwand.com/EN/Rhodobacter_sphaeroides))

### 38. Beauveria bassiana

Basic identity, targets and most crops are right, but AMIS has no safety warning although the EPA label requires gloves and a respirator, the fungus is a listed allergen, rare eye infections occur, and the label warns it can harm honey bees. The strain list mixes up products (GHA vs ATCC 74040; HF23 is a poultry-house bait, not Mycotrol), storage '<4°C' and 24-hour diluted life contradict the label, and soil-drench/trunk uses are unsupported.

ok 11 · partly 7 · wrong 4 · unsupported 19

- **partly** `application`: Foliar spray: on label. Soil drench and trunk application: not on label found ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **partly** `temp`: Culture growth ~8–35°C, optimum 25–28°C across 65 isolates; AMIS min (15) too high ([source](https://agris.fao.org/search/en/records/65dfdd480f3e94b9e5dd01ef))
- **partly** `documentedCrops`: Most are on the GHA label (pepper/chili, coconut, guava, lime, longan, lychee, okra, papaya, passion fruit, rambutan, tomato, orchid). Not found on label: cocoa, pomelo (citrus group may cover), oil palm ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **wrong** `strains`: ATCC 74040 and GHA are two different strains: GHA is in BotaniGard AND Mycotrol (Certis USA); ATCC 74040 is Naturalis. HF23 is balEnce (poultry-house beetle bait), not Mycotrol. No source found for 'Bba 5653 / Ostrinil'. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **partly** `shelf_life`: GHA ES label: not for sale or use after up to 6 months from manufacture; other forms not checked ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **wrong** `shelf_life_diluted_hours`: Label: spores are harmed if left overnight or longer in water — spray the same day ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **partly** `storage_conditions`: Label: store cool and dry between 40 and 85°F (4–29°C); stability falls above 85°F; refrigeration not required ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **wrong** `storage_temp`: Label storage range is 4–29°C (40–85°F), not below 4°C ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **partly** `activation_method`: Label: mix in water, begin at first pest appearance, repeat at 2–5 day intervals for whiteflies/aphids; the oil rate is not from the label ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **partly** `notes`: Oil/evening advice plausible but unsourced; 'effective against soil pests when drenched' not supported by label found ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))
- **wrong** `safety_warning`: A warning IS needed: allergen (TRBA 'A'), rare eye infections, label requires respirator and gloves, and it is potentially pathogenic to honey bees ([source](https://www3.epa.gov/pesticides/chem_search/ppls/082074-00017-20241126.pdf))

### 39. Metarhizium anisopliae

AMIS's general picture (soil insect killer, green spores) is right, but its strain list is badly wrong: F52 and V275 are the same strain, now Metarhizium brunneum, and Green Muscle is M. acridum. There is no safety warning although the fungus is a listed allergen and labels warn of eye/inhalation irritation; termite claims, temperature/pH and all shelf-life numbers have no source. Best-documented local use (oil palm rhinoceros beetle, MPOB field trials) is missing from its benefits.

ok 9 · partly 6 · wrong 2 · unsupported 24

- **partly** `latin`: Valid name, but now a narrower species; several listed strains belong to M. brunneum / M. acridum ([source](https://en.wikipedia.org/wiki/Metarhizium_anisopliae))
- **partly** `benefits`: Soil insect / white grub (scarab) pathogen supported (rhinoceros beetle field data). Termite and root mealybug control: no source found in this check ([source](https://jopr.mpob.gov.my/research-in-the-commercialization-of-metarhizium-anisopliae-hyphomycetes-for-biocontrol-of-the-rhinoeros-beetle-oryctes-rhinoceros-scarabaeidae-in-oil-palm/))
- **partly** `application`: Breeding-site and soil/granule applications documented; 'soil drench' not specifically checked ([source](https://jopr.mpob.gov.my/application-of-powder-formulation-of-metarhizium-anisopliae-to-control-oryctes-rhineceros-in-rotting-oil-palm-residues-under-leguminous-cover-crops/))
- **partly** `documentedCrops`: Oil palm (field) and mango (ICIPE 69) supported; coconut, sugarcane, corn, turf not checked (turf on US Met52 labels per Cornell). 'corn' and 'maize' are duplicates ([source](https://cals.cornell.edu/integrated-pest-management/outreach-education/fact-sheets/metarhizium-spp-biocontrol-agent-factsheet))
- **wrong** `strains`: F52 and V275 are the SAME strain and are now Metarhizium brunneum (Met52, Novozymes, discontinued 2020; Lalguard M52). Green Muscle is M. acridum IMI 330189, not V275. ARSEF 2575: no source found in this check (it is usually cited as M. robertsii). ([source](https://bura.brunel.ac.uk/bitstream/2438/32157/1/Comparative%20genomics%20of%20Metarhizium%20brunneum%20strains%20V275%20and%20ARSEF%204556%20unraveling%20intraspecies%20diversity.pdf))
- **partly** `propagation_notes`: Green conidia: correct (Cornell). Growth speed claim unsourced ([source](https://cals.cornell.edu/integrated-pest-management/outreach-education/fact-sheets/metarhizium-spp-biocontrol-agent-factsheet))
- **partly** `notes`: Soil insects supported; 'best for termite management in orchards' unsupported ([source](https://jopr.mpob.gov.my/research-in-the-commercialization-of-metarhizium-anisopliae-hyphomycetes-for-biocontrol-of-the-rhinoeros-beetle-oryctes-rhinoceros-scarabaeidae-in-oil-palm/))
- **wrong** `safety_warning`: A warning is needed: listed allergen (TRBA 'A'); labels say may irritate eyes and be harmful if inhaled; may be toxic to fish ([source](https://cals.cornell.edu/integrated-pest-management/outreach-education/fact-sheets/metarhizium-spp-biocontrol-agent-factsheet))

### 40. Isaria fumosorosea (now Cordyceps fumosorosea)

AMIS's identity and target pests are basically right, but the name is outdated (Cordyceps fumosorosea) and its key selling point, better UV tolerance allowing daytime spraying, has no source; the label instead stresses high humidity. AMIS wrongly says to avoid copper fungicides (label allows copper), gives 1–2 months opened shelf life where the label says 30 days, and lacks the label's respirator/allergy and bee warnings.

ok 9 · partly 11 · wrong 3 · unsupported 17

- **partly** `latin`: Now Cordyceps fumosorosea; labels still use Isaria ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC5729716))
- **wrong** `genus`: Cordyceps (since 2017) ([source](https://gbif.org/species/2598178))
- **partly** `benefits`: Whitefly and aphid control on label. 'Semi-resistant to UV' / 'more UV tolerant than Beauveria': no source found ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `application`: Foliar spray, plus soil drench and chemigation are also on the label ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `source`: Found in infected/dead insects and some soils ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `documentedCrops`: Label covers vegetables, fruits (incl. citrus), ornamentals; individual tropical crops (durian, jackfruit, soursop, etc.) not named ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `strains`: Apopka 97 / PFR-97 by Certis is correct (PreFeRal/Biobest is the EU brand, not verified here). ARSEF 3581: no source found ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `shelf_life`: Label storage stability claim is 1 year refrigerated (WDG); other forms not checked ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **wrong** `shelf_life_opened`: Label: use within 30 days after opening (refrigerated) ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `storage_temp`: Label: about 4°C (39–40°F), refrigerated, not below ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `activation_method`: Label: agitate 20–30 min in water to hydrate spores; humidity ≥80% for 8–10 h needed. UV claim unsupported ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `avoid_with`: Label: CAN be mixed with copper fungicides; do not mix with other fungicides or apply within 5 days of them ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **wrong** `notes`: 'Better UV tolerance, can apply in daytime' has no source; label stresses high humidity (≥80% RH for 8–10 h) instead ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))
- **partly** `safety_warning`: Label requires gloves and a particulate respirator (allergy risk) and bee precautions outdoors; a handling warning should be shown ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00019-20180216.pdf))

### 41. Serratia marcescens

AMIS treats this as a mild soil biocontrol bug, which badly understates the risk: Serratia marcescens is a TRBA risk group 2 opportunistic pathogen behind many newborn-ICU outbreaks, and its reference strain ATCC 13880 is not non-pathogenic. Biocontrol traits (prodigiosin, chitinase) are real but only shown in lab/pot tests, there is no registered product, and the claim that red colour confirms activity is wrong.

ok 6 · partly 4 · wrong 3 · unsupported 28

- **partly** `functions`: Biocontrol supported at lab/pot level; phosphate and pgpr not checked ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7356639))
- **partly** `benefits`: Prodigiosin and chitinase are real; N fixation not supported; red pigment is real but colour does not prove antifungal activity ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7356639))
- **wrong** `safety_warning`: AMIS only says not for raw leafy vegetables. Needed: opportunistic hospital pathogen (RG 2) causing newborn ICU outbreaks; do not propagate or use unregistered products ([source](https://mdpi.com/1660-4601/16/4/610))
- **partly** `temp`: Type strain: no growth at 10 C (AMIS min 10 wrong for type strain), grows at 37 and 41 C ([source](https://bacdive.dsmz.de/strain/5165))
- **wrong** `activation_method`: Red colour shows prodigiosin pigment only; it does not confirm useful activity, and many strains are not red ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7356639))
- **partly** `notes`: Soil-only caution reasonable but understated; safety needs stronger wording ([source](https://mdpi.com/1660-4601/16/4/610))
- **wrong** `strains`: ATCC 13880 is the type strain (from pond water) but it is TRBA risk group 2, not non-pathogenic; RS-5 not verified ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-30121))

### 42. Burkholderia cepacia

AMIS is right that this is a BSL-2 organism dangerous to cystic fibrosis patients and tells smallholders to use Bacillus instead - good. The key missing facts: 'B. cepacia' is a species complex, and the US EPA cancelled all its biopesticide products (DENY/Blue Circle) around 2002-2003 and now restricts any new use under TSCA, so there is no legal agricultural product. Temperature limits and all numeric handling fields are only partly right or unsourced.

ok 6 · partly 7 · wrong 0 · unsupported 28

- **partly** `taxonomy`: Betaproteobacteria; Burkholderiales; Burkholderiaceae correct, but 'B. cepacia' is really a species complex (Bcc) ([source](https://bacdive.dsmz.de/strain/1906))
- **partly** `functions`: Antifungal/biocontrol real (former products); nitrogen_fixation, potassium, phosphate not checked ([source](https://www3.epa.gov/pesticides/chem_search/ppls/063950-00001-19951229.pdf))
- **partly** `benefits`: Pyrrolnitrin and biocontrol are genuine traits; N fixation claim not supported ([source](https://www3.epa.gov/pesticides/chem_search/ppls/063950-00001-19951229.pdf))
- **partly** `application`: Was used as seed/soil treatment but products are cancelled; no legal farm use now ([source](https://www.govinfo.gov/content/pkg/FR-2002-08-28/pdf/02-21676.pdf))
- **partly** `safety_warning`: AMIS does warn BSL-2 and 'professional only', which is good, but should say outright: do not use; US EPA cancelled all products and restricts new uses ([source](https://www.govinfo.gov/content/pkg/FR-2002-08-28/pdf/02-21676.pdf))
- **partly** `temp`: Type strain grows 5-37 C, not at 41 C (AMIS max 40 roughly ok, min 15 not supported) ([source](https://bacdive.dsmz.de/strain/1906))
- **partly** `strains`: AMIS correctly flags the Deny/Blue Circle (Helena/Stine) registration as withdrawn and ATCC 25416 as CF-risk type strain; registrant was Stine, not Helena, and strains were J82/M54 ([source](https://www.govinfo.gov/content/pkg/FR-2002-08-28/pdf/02-21676.pdf))

### 43. Enterobacter cloacae

AMIS's biology is roughly right (facultative anaerobic Gram-negative rod with growth-promoting traits) but all its numbers are unsourced and the growth-promotion claims are only lab-level with no product. Most importantly, its safety note understates the risk: E. cloacae is a risk group 2 ESKAPE opportunistic hospital pathogen, so it should carry a clear do-not-propagate, handle-with-care warning.

ok 6 · partly 4 · wrong 0 · unsupported 30

- **partly** `functions`: N fixation, P and hormone traits are reported in lab studies; no field/product evidence ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6750132))
- **partly** `benefits`: Gibberellin, siderophore, N and P traits reported in lab; not field-validated ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6750132))
- **partly** `safety_warning`: AMIS says soil-only, which helps, but omits that this is a risk group 2 ESKAPE opportunistic pathogen; stronger handling warning needed ([source](https://lpsn.dsmz.de/species/enterobacter-cloacae))
- **partly** `notes`: 'Avoid human exposure' is right; growth-promotion claims only lab-level ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6750132))

### 44. Klebsiella variicola

The nitrogen-fixing endophyte biology and the maize/sugarcane/banana associations are genuine (lab/greenhouse level, no product). The serious problem is safety framing: AMIS presents K. variicola as a safe 'agricultural' alternative to the pathogen K. pneumoniae, but K. variicola is itself a risk group 2 opportunistic human pathogen and a frequent bloodstream-infection cause, so a clear handling warning is required. All numeric fields are unsourced.

ok 5 · partly 6 · wrong 1 · unsupported 29

- **partly** `documentedCrops`: Maize, sugarcane, banana have research (endophyte) support; most other AMIS crops unsupported ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6609320))
- **partly** `taxonomy`: Family Enterobacteriaceae correct. AMIS's 'honest_note' is partly wrong: K. variicola is itself a risk group 2 opportunistic human pathogen, not a safe organism cleanly separate from K. pneumoniae ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4245126/))
- **partly** `functions`: Nitrogen fixation and endophytic PGPR reported in lab/greenhouse studies; no field product ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6609320))
- **partly** `benefits`: Endophytic N fixation is genuine; maize/sugarcane association documented in research ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6609320))
- **partly** `notes`: 'Use agricultural strain only' is reasonable, but the stated reason (that K. variicola is safe while clinical K. pneumoniae is not) is misleading - K. variicola itself can infect people ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4245126/))
- **partly** `strains`: At-22 = ATCC BAA-830 is the K. variicola type strain (banana/sugarcane) - correct; F2 EMBRAPA maize isolate plausible but not verified here ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-15968))
- **wrong** `safety_warning`: AMIS gives no safety_warning and implies the agricultural strain is safe; in fact K. variicola is a risk group 2 opportunistic pathogen - a clear warning is needed ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4245126/))

### 45. Frankia alni

Name and taxonomy are correct and it is harmless, but AMIS mixes up host groups: F. alni is the alder (Betulaceae/Myricaceae) symbiont, while Casuarina/Allocasuarina strains are now Frankia casuarinae, so the 'Casuarina specialist' notes and strain AvcI1 as a Casuarina strain are wrong. The temperature/pH ranges, survival and shelf-life values are unsupported; DSMZ grows the type strain at 28 °C (AMIS max 30 °C, opt 22 °C unsupported).

ok 8 · partly 4 · wrong 1 · unsupported 27

- **partly** `type`: bacterium, but a filamentous actinomycete ([source](https://lpsn.dsmz.de/species/frankia-alni))
- **partly** `oxygen`: aerobic organism with oxygen-protecting vesicles; no explicit culture statement found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC1716269/))
- **partly** `source`: soil and root nodules of alder ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC1716269/))
- **wrong** `notes`: 'Casuarina & Allocasuarina specialist' is wrong for F. alni (that is F. casuarinae); alder/agroforestry use is plausible but no product found ([source](https://lpsn.dsmz.de/species/frankia-casuarinae))
- **partly** `strains`: ACN14a is the type strain (DSM 45986, CECT 9034), from Alnus viridis subsp. crispa, genome sequenced; ATCC BAA-1021 not verified; AvcI1 is not a Casuarina strain (Casuarina type strain is CcI3, F. casuarinae) ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-45986))

### 46. Gluconobacter oxydans

Identity, gram type, oxygen and taxonomy are correct, and the strain references are real. But G. oxydans is an industrial fermentation organism, not a documented farm inoculant: the phosphate-solubilising crop benefit is plausible chemistry with no crop trial found, the crop list is unsupported, and the isolation source is sugary/acidic niches (type strain from beer), not soil. AMIS's own 'limited agricultural utility' note is apt.

ok 9 · partly 4 · wrong 0 · unsupported 28

- **partly** `functions`: phosphate / mineral_solubiliser: mechanistically plausible (gluconic acid) but no crop trial for G. oxydans found ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-3503))
- **partly** `benefits`: Gluconic acid production and industrial fermentation: ok (it is a major industrial organism); P solubilisation benefit to crops: not demonstrated for this species ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-3503))
- **partly** `temp`: Grows ~25-30 °C, no growth at 35-37 °C; AMIS max 35 is at the edge, opt 25 plausible ([source](https://bacdive.dsmz.de/strain/48))
- **partly** `source`: Type strain from beer; genus from sugary/acidic niches (flowers, fruit). AMIS 'soil' not the documented source ([source](https://bacdive.dsmz.de/strain/48))

### 47. Nitrosomonas europaea

This record is among the more accurate: identity, taxonomy, oxygen, nitrification function, pH range, and the 'lab-only / cannot propagate' notes are all correct. The main gaps are the unsupported rice/paddy inoculant use (nitrifiers establish naturally in soil, so added inoculant has no demonstrated crop benefit) and the shelf-life/fermentation numbers, which have no source.

ok 15 · partly 2 · wrong 0 · unsupported 23

- **partly** `temp`: Grows ~20-30 °C; AMIS min 10/opt 28/max 35 is broadly plausible but the reported range is narrower (20-30 °C) ([source](https://gbif.org/species/165596000))
- **partly** `strains`: ATCC 19718 is the genome-sequenced type strain (ok). 'Nm50 enhanced nitrification at low pH' not verified ([source](https://www.atcc.org/products/19718))

### 48. Nitrobacter winogradskyi

Accurate on identity, taxonomy, nitrite-oxidation function and the 'lab-only, pairs with Nitrosomonas' notes. It is a facultative chemolithoautotroph (can also grow on organics), a nuance AMIS misses. The rice/paddy inoculant use is unsupported (nitrifiers colonise soil naturally), and the temperature, pH and shelf-life numbers have no source.

ok 13 · partly 2 · wrong 0 · unsupported 25

- **partly** `oxygen`: Aerobic, but a FACULTATIVE chemolithoautotroph (can also grow on organics) - AMIS 'aerobic' is right but misses this nuance ([source](https://www.osti.gov/biblio/989537))
- **partly** `strains`: ATCC 25391 is the type strain (ok, = strain 255/Nb-255, genome-sequenced). 'Nb-255 used in reactor systems' plausible; the two AMIS entries may actually be the same strain ([source](https://www.osti.gov/biblio/989537))

### 49. Cyanobacteria (mixed) (now Not a single species: mixed heterocystous cyanobacteria (blue-green algae, BGA), e.g. Nostoc, Anabaena, Aulosira)

AMIS's paddy use (broadcast on flooded rice after transplanting) is supported, but it overstates the benefit: TNAU gives 20–30 kg N per HECTARE under ideal conditions, not per acre. AMIS has no safety warning although some Anabaena/Nostoc-type cyanobacteria can make liver and nerve toxins. The strain entry 'Anabaena variabilis ATCC 29413 – IARI BGA inoculant' could not be verified, and most numbers (temp, pH, survival) are unsupported.

ok 6 · partly 8 · wrong 1 · unsupported 26

- **partly** `latin`: mixed culture of Nostoc, Anabaena, Aulosira and others, not just Anabaena + Nostoc ([source](https://agritech.tnau.ac.in/org_farm/orgfarm_biofertilizertechnology.html))
- **partly** `genus`: 'Cyanobacteria' is a phylum, not a genus ([source](https://www.epa.gov/cyanohabs/learn-about-cyanobacteria-and-cyanotoxins))
- **partly** `paddy_niche`: floodwater surface, photosynthetic – ok; TNAU timing is 7–10 days after transplanting (AMIS 1–2 weeks, close) ([source](https://agritech.tnau.ac.in/org_farm/orgfarm_biofertilizertechnology.html))
- **partly** `functions`: N fixation ok; 'pgpr' and 'compost activator' unsupported ([source](https://agritech.tnau.ac.in/org_farm/orgfarm_biofertilizertechnology.html))
- **partly** `benefits`: photosynthetic N fixation in rice ok; soil carbon and exopolysaccharide claims not checked ([source](https://agritech.tnau.ac.in/org_farm/orgfarm_biofertilizertechnology.html))
- **partly** `application`: broadcast on flooded field ok; soil drench not found ([source](https://agritech.tnau.ac.in/org_farm/orgfarm_biofertilizertechnology.html))
- **partly** `soil_survival_days`: dry soil inoculum survives more than 2 years in storage (TNAU); field survival not given ([source](https://agritech.tnau.ac.in/org_farm/orgfarm_biofertilizertechnology.html))
- **partly** `notes`: self-multiplying in flooded paddy and soil-based multiplication supported; '20–30 kg N/acre' WRONG unit – TNAU says 20–30 kg N/ha under ideal conditions ([source](https://agritech.tnau.ac.in/org_farm/orgfarm_biofertilizertechnology.html))
- **wrong** `safety_warning`: a caution is needed: some cyanobacteria (Dolichospermum/Anabaena, Nostoc) can produce liver and nerve toxins ([source](https://www.epa.gov/cyanohabs/learn-about-cyanobacteria-and-cyanotoxins))

### 50. Anabaena azollae (now Trichormus azollae (Strasburger) Komárek & Anagnostidis 1989 (ICN); genome-sequenced strain called 'Nostoc azollae' 0708)

The basic idea (Azolla-Anabaena for rice N) is right, but AMIS overstates and mixes units: TNAU gives 40–60 kg N per hectare per rice crop, not 40+ kg N per acre. The name is outdated (Trichormus azollae / 'Nostoc azollae'), 0708 is not a 'type strain' but the genome-sequenced symbiont of Azolla filiculoides that cannot grow outside the fern, and the IRRI isolate entry is unverified. AMIS 'repro_speed: slow' conflicts with the fast Azolla multiplication it also claims.

ok 8 · partly 6 · wrong 2 · unsupported 25

- **partly** `latin`: old name; LPSN correct name Trichormus azollae; sequenced strain 'Nostoc azollae' 0708 ([source](https://lpsn.dsmz.de/species/trichormus-azollae))
- **wrong** `genus`: genus Trichormus (or Anabaena/Nostoc in older usage), not 'Cyanobacteria' ([source](https://lpsn.dsmz.de/species/trichormus-azollae))
- **partly** `taxonomy`: Cyanobacteriota; Nostocales; Nostocaceae ('mixed' is wrong for a single species) ([source](https://lpsn.dsmz.de/species/trichormus-azollae))
- **partly** `paddy_niche`: inside Azolla leaf cavities with N fixation in heterocysts (ok); 'microaerophilic' not stated ([source](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0011486))
- **partly** `functions`: N fixation ok; 'root' not applicable ([source](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0011486))
- **partly** `propagation_category`: propagated on farm as living Azolla (nursery); the cyanobacterium itself cannot grow outside the fern ([source](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0011486))
- **partly** `notes`: water, sunlight and phosphorus (superphosphate) needed – ok; '40+ kg N/acre' wrong unit (40–60 kg N/ha per crop); '1 bucket = 1 acre in 3–4 weeks' unsupported; feed use ok ([source](https://agritech.tnau.ac.in/org_farm/orgfarm_biofertilizertechnology.html))
- **wrong** `strains`: 'Nostoc azollae' 0708 is the genome-sequenced symbiont of Azolla filiculoides, not a type strain, and cannot grow outside the fern; IRRI A. caroliniana isolate not verified ([source](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0011486))

### 51. Bacillus thuringiensis var. israelensis

Bti is risk group 1 and is registered mainly as a larvicide for mosquito and blackfly larvae in water, plus a soil drench for fungus gnats in greenhouses. It is not a foliar crop insecticide. AMIS has the wrong strain for Gnatrol (it is AM65-52), the wrong company and strain for Aquabac (Becker Microbial, BMP 144), a wrong storage temperature (labels say 15-30 °C, not below 4 °C), and no handling warning.

ok 6 · partly 8 · wrong 3 · unsupported 7

- **wrong** `storage_conditions / storage_temp`: Labels say store in a cool, dry place: VectoBac 12AS below 30 °C (86 °F); VectoBac WDG / Gnatrol 15-30 °C (59-86 °F). Refrigeration below 4 °C is not required. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00056-20260910.pdf))
- **wrong** `strain: IPS-78`: Gnatrol (WDG/DG) is an alternate brand of VectoBac WDG and contains strain AM65-52, not IPS-78. ([source](https://ordspub.epa.gov/ords/pesticides/cswu/ppls/73049-56))
- **wrong** `safety_warning`: Low human risk (EPA), but labels require a particulate respirator for mixers/applicators (allergy risk) and gloves for WDG; REI 4 h for WPS uses. A short handling warning is needed. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00038-20190311.pdf))
- **partly** `name / latin`: Accepted species: Bacillus thuringiensis; 'israelensis' is a serovar/subspecies without standing in nomenclature (write 'B. thuringiensis subsp. israelensis'). ([source](https://lpsn.dsmz.de/species/bacillus-thuringiensis))
- **partly** `taxonomy`: Bacteria / Bacillota / Bacilli / Caryophanales / Bacillaceae. LPSN now treats Bacillales as a synonym of Caryophanales; BacDive lists order Caryophanales. Phylum, class and family are correct. ([source](https://lpsn.dsmz.de/family/bacillaceae))
- **partly** `benefits`: Mosquito, blackfly and fungus gnat larvae (EPA). EPA says it does not affect honey bees; EFSA found low risk to bees, other non-target arthropods and soil organisms. 'Safe' should be 'low risk'. ([source](https://www.epa.gov/mosquitocontrol/bti-mosquito-control))
- **partly** `documentedCrops`: Labels cover greenhouse/nursery ornamentals and indoor plantscapes, greenhouse vegetables (tomato, leafy and cole crops, cucumber, pepper, eggplant), and water in rice and other crop fields. Orchid and palm are not named. ([source](https://www3.epa.gov/pesticides/chem_search/ppls/073049-00056-20260910.pdf))
- **partly** `temp`: EFSA: optimum 25-35 °C for AM65-52; growth up to about 45 °C depends on pH. Minimum not found. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7720412/))
- **partly** `source`: AM65-52 was first isolated from Culex mosquito larvae in Israel (EFSA). ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7720412/))
- **partly** `notes`: Targets are right (also blackfly larvae). EPA: no effect on honey bees; EFSA: low risk to bees and soil organisms. WHO approval not checked. ([source](https://www.epa.gov/mosquitocontrol/bti-mosquito-control))
- **partly** `strain: AM65-52`: VectoBac = AM65-52 (Sumitomo Biorational, formerly Valent). Aquabac is strain BMP 144 from Becker Microbial Products, not AM65-52/Valent. ([source](https://ordspub.epa.gov/ords/pesticides/cswu/ppls/62637-3))

### 52. Paenibacillus elgii

P. elgii is a risk group 1 soil/root bacterium with strong antifungal compounds in lab work only. There is no commercial product, so AMIS claims about a 'commercial product', shelf life and Phytophthora control are unsupported. Strain B69 is wrongly called the type strain 'KCTC 3832' (that is Brevibacillus formosus); the type strain is SD17 = DSM 22254.

ok 5 · partly 7 · wrong 2 · unsupported 5

- **wrong** `strains: B69`: B69 is a Chinese soil isolate, not the type strain. KCTC 3832 is Brevibacillus formosus. Type strain is SD17 = DSM 22254 = KCTC 10016BP. Pelgipeptin part is correct. ([source](https://kctc.kribb.re.kr/en/collection/view?sn=3832))
- **wrong** `notes / propagation_notes`: No commercial P. elgii product exists; no source found for Pythium/Phytophthora control. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3479019))
- **partly** `taxonomy`: LPSN now lists order Caryophanales. ([source](https://lpsn.dsmz.de/species/paenibacillus-elgii))
- **partly** `functions`: Antifungal activity shown in the lab; no field or product evidence. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3479019))
- **partly** `benefits`: Pelgipeptins are real (strain B69) and broad-spectrum in the lab. Biocontrol value is not proven in the field. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3479019))
- **partly** `temp`: Grows about 20-45 °C, optimum 32.5 °C; no growth at 10 °C. ([source](https://bacdive.dsmz.de/strain/11607))
- **partly** `ph`: pH 6-8.5, optimum 7. ([source](https://bacdive.dsmz.de/strain/11607))
- **partly** `propagation_gram_type`: Gram-variable in one source, positive in another. ([source](https://bacdive.dsmz.de/strain/11607))
- **partly** `strains: HOA73`: Real Korean isolate from tomato field soil; studied against Botrytis gray mold, not Phytophthora in strawberry. ([source](https://ppjonline.org/journal/view.php?number=324))

### 53. Paenibacillus glucanolyticus

P. glucanolyticus is a risk group 1 soil bacterium known for glucan-degrading enzymes, with rare opportunistic human infections on record. Farm evidence is limited to one black pepper pot study; there is no commercial product, so AMIS 'commercial formulation', shelf-life and crop claims are unsupported. The AMIS type strain number ATCC 55078 is wrong (correct: ATCC 49278 = DSM 5162).

ok 4 · partly 6 · wrong 2 · unsupported 7

- **wrong** `strains: ATCC 55078`: Type strain is ATCC 49278 = DSM 5162 = S93. ([source](https://www.atcc.org/products/49278))
- **wrong** `notes / propagation_notes`: No commercial P. glucanolyticus product exists; no source for Trichoderma synergy.
- **partly** `taxonomy`: LPSN: order Caryophanales; former name Bacillus glucanolyticus is missing. ([source](https://lpsn.dsmz.de/species/paenibacillus-glucanolyticus))
- **partly** `functions`: Growth promotion: one pot study (black pepper). Biocontrol and compost use: no source found. ([source](https://updatepublishing.com/journal/index.php/josac/article/view/4988))
- **partly** `benefits`: Glucanase production is confirmed; fungal cell wall degradation in soil and soil enzyme benefits are not shown. ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-5162))
- **partly** `temp`: Grows 25-45 °C, not at 10 °C; cultured at 28-30 °C. Max 38 is too low. ([source](https://bacdive.dsmz.de/strain/11495))
- **partly** `oxygen`: Sources differ: aerobe or facultative anaerobe. ([source](https://bacdive.dsmz.de/strain/11495))
- **partly** `safety_warning`: Risk group 1, but rare human infections (pacemaker endocarditis, abscesses) are reported. A short hygiene note is advisable. ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3811670/))

### 54. Saccharomyces cerevisiae

Mostly reasonable on identity and biology, but the temperature range (grows to ~45 °C) and pH optimum (~4.5) are off. Field evidence exists for foliar yeast sprays on legumes, onion, garlic and pepper (mostly Egyptian trials), not for the 20 tropical crops listed; strain 'Sg-1' and the KNF claims have no source.

ok 5 · partly 10 · wrong 0 · unsupported 9

- **partly** `functions`: Biostimulant (field foliar trials) and IAA production (lab) supported; 'pgpr' is a bacterial term; compost activator no source found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC8142971))
- **partly** `benefits`: Yeast is rich in B vitamins and cell-wall mannans (general knowledge, not shown to benefit plants); soil biology stimulant no source found ([source](https://abs.bibl.u-szeged.hu/index.php/abs/article/download/2971/2944/3116))
- **partly** `application`: Field trials mostly used foliar spray; seed coating in commercial products ([source](https://abs.bibl.u-szeged.hu/index.php/abs/article/download/2971/2944/3116))
- **partly** `temp`: Grows ~3–45 °C; optimum ~30–32 °C ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3067424))
- **partly** `ph`: Optimum ~4.5 for baker's yeast; grows at pH 2.5–6 tested; AMIS optimum too high ([source](https://pubmed.ncbi.nlm.nih.gov/18546405/))
- **partly** `source`: Fruit, tree sap, insects, fermented foods
- **partly** `fermentation`: Temperature fine; optimum pH ~4.5 lower than stated ([source](https://pubmed.ncbi.nlm.nih.gov/18546405/))
- **partly** `propagation_category / difficulty / gram_type`: Bread yeast is easily available; farm multiplication without contamination control is unverified
- **partly** `strains`: S288C correct; 'Sg-1' and 'KNF strain' no source found ([source](https://www.atcc.org/products/204508))
- **partly** `notes`: Bread yeast is S. cerevisiae (ok); plant metabolism / soil diversity claims no source found

### 55. Yarrowia lipolytica

Identity and oxygen are right, but AMIS overstates farm use: phosphate solubilisation and oil degradation are lab findings, no crop use or commercial farm product was found, and the 37 °C maximum is too high (about 34 °C). It is risk group 1 but a rare opportunistic pathogen in catheterised hospital patients, which AMIS does not mention; strain W29 is wrongly called the type strain.

ok 4 · partly 7 · wrong 0 · unsupported 11

- **partly** `functions`: Phosphate solubilisation and oil degradation: lab evidence only; pgpr no source found ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3356734/))
- **partly** `benefits`: First three supported (lab/industrial); heavy metal tolerance not checked ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6302869))
- **partly** `temp`: Max growth near 34 °C; 37 °C too high ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6302869))
- **partly** `source`: Cheese, meat, oil-polluted soil and seawater ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6302869))
- **partly** `activation / propagation`: Lab-only is fair, but no commercial farm product was found to dilute
- **partly** `strains`: W29/CLIB 89/ATCC 20460 is a real reference strain but NOT the type strain; NCYC 2904 not verified ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6302869))
- **partly** `safety_warning`: Risk group 1, but a rare opportunistic pathogen (catheter-related bloodstream infections); a short note for immunocompromised users is advisable ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6302869))

### 56. Candida tropicalis

Seriously wrong and unsafe. AMIS presents C. tropicalis as a compost activator to multiply on farms with no safety warning, but it is a risk group 2 human pathogen on the WHO 2022 high-priority fungal pathogen list (55–60% mortality in invasive infections, growing azole resistance). Farm evidence is one rice seedling study; 'biofilm formation' listed as a benefit is a virulence trait; the strain listed as type strain is wrong.

ok 2 · partly 4 · wrong 8 · unsupported 9

- **partly** `functions`: Growth promotion: one seedling study; biocontrol and compost activator no source found ([source](https://rune.une.edu.au/web/handle/1959.11/11388))
- **wrong** `benefits`: Chitosan production no source found; biofilm formation is a VIRULENCE trait (helps infect catheters), not a farm benefit ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC11210624))
- **wrong** `application`: Should not be applied on farms (WHO high-priority pathogen) ([source](https://www.who.int/news/item/25-10-2022-who-releases-first-ever-list-of-health-threatening-fungi))
- **wrong** `temp`: Grows at 40 °C (human body temperature pathogen); 38 °C max is too low ([source](https://mycology.adelaide.edu.au/candida))
- **partly** `oxygen`: Facultative anaerobe (ferments sugars)
- **partly** `source`: Human body flora, hospital infections; also soil and water ([source](https://mycology.adelaide.edu.au/candida))
- **partly** `fermentation`: Lab culture conditions plausible, but culturing requires BSL-2 ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-11953))
- **wrong** `activation_method / propagation_notes`: Multiplying a risk group 2 pathogen in compost is unsafe ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC11210624))
- **wrong** `propagation_category / difficulty`: Should not be propagated on farm
- **wrong** `strains`: Type strain is DSM 11953 (CBS 94), not ATCC 20336; Ct-K1 no source found ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-11953))
- **wrong** `notes`: No evidence; unsafe use
- **wrong** `safety_warning`: A strong warning is REQUIRED: risk group 2, WHO high-priority fungal pathogen, high mortality in bloodstream infections ([source](https://www.who.int/news/item/25-10-2022-who-releases-first-ever-list-of-health-threatening-fungi))

### 57. Aspergillus niger

The phosphate-solubilising role is real (field trials with rock phosphate, variable), but AMIS encourages open-tray farm multiplication of a mould that German classification puts in risk group 2 for toxins, that causes ear and lung infections and allergy, and of which most strains make fumonisin B2 and some ochratoxin A. AMIS also omits that A. niger is a crop pathogen (onion, garlic, peanut, grape) and mislabels ATCC 1015 as the type strain.

ok 5 · partly 6 · wrong 2 · unsupported 9

- **partly** `type / taxonomy`: Family now Aspergillaceae (Trichocomaceae is older placement) ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-aspergillus-awamori-strain-aspergillus-brasiliensis-strain.html))
- **partly** `benefits`: Citric acid/enzymes ok; 'strongest' is an unsupported superlative ([source](https://agris.fao.org/search/en/records/65dff31a0f3e94b9e5ddf192))
- **partly** `temp`: Grows 6–47 °C, optimum ~30–37 °C ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-aspergillus-awamori-strain-aspergillus-brasiliensis-strain.html))
- **partly** `fermentation`: Temperature fits; PDA is a lab agar, not a solid-state fermentation substrate
- **wrong** `propagation_method / propagation_category / propagation_notes`: Unsafe advice: farm SSF cannot check for ochratoxin A / fumonisin-producing strains or contamination by A. flavus/A. fumigatus, and spore harvest causes heavy exposure. A dust mask alone is not enough for vulnerable people ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3154942/))
- **partly** `strains`: ATCC 1015 is a genome-sequenced citric-acid strain but NOT the type strain (neotype ATCC 16888/CBS 554.65); NRRL 3 = ATCC 9029 = DSM 2466 exists (DSMZ risk group 2 T) ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-2466))
- **partly** `notes`: Commercial product preferred is good advice; 'most potent' unsupported
- **wrong** `safety_warning`: A clear warning is needed: DSMZ risk group 2 (toxin), otomycosis and lung infections, allergy, and many strains produce ochratoxin A and fumonisin B2; also a crop pathogen of onion/peanut/grape ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-aspergillus-awamori-strain-aspergillus-brasiliensis-strain.html))

### 58. Aspergillus awamori (now Aspergillus niger (most strains sold or studied as 'A. awamori'); the A. awamori neotype is A. welwitschiae; the Japanese awamori/black koji mould is A. luchuensis)

The name is taxonomically unstable (most strains are A. niger; the neotype is A. welwitschiae), so this entry largely duplicates A. niger. AMIS gives no safety warning and recommends farm solid-state multiplication, although a Canadian assessment found the reference 'A. awamori' strain produces ochratoxin A and fumonisin B2. Crop list, phytase superiority and most numbers are unsupported.

ok 1 · partly 9 · wrong 2 · unsupported 10

- **partly** `name/latin/genus`: Unstable name: most strains are A. niger; neotype = A. welwitschiae; koji mould = A. luchuensis ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3665839))
- **partly** `type / taxonomy`: Family now Aspergillaceae
- **partly** `functions`: P-solubilising use reported; field yield effect not verified ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-aspergillus-awamori-strain-aspergillus-brasiliensis-strain.html))
- **partly** `benefits`: Phytase/enzyme production known industrially; soil benefit not shown
- **partly** `application`: Soil with rock phosphate in trials; compost no source found
- **partly** `temp`: As A. niger: 6–47 °C, optimum ~30–37 °C ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-aspergillus-awamori-strain-aspergillus-brasiliensis-strain.html))
- **partly** `source`: Soil, plant debris, fermented foods
- **partly** `fermentation`: Temperature plausible; PDA is lab agar, not SSF medium
- **wrong** `propagation_method / propagation_notes`: Same toxin and spore-exposure hazards as A. niger; farm SSF is unsafe; heat-tolerance and phytase superiority claims unsupported ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-aspergillus-awamori-strain-aspergillus-brasiliensis-strain.html))
- **partly** `strains`: Neotype of A. awamori is CBS 557.65 = NRRL 4948, not IFO 4033; NRRL 3112 not verified ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC3665839))
- **wrong** `safety_warning`: Warning needed: 'A. awamori' ATCC 22342 makes ochratoxin A and fumonisin B2; same infection/allergy risks as A. niger ([source](https://www.canada.ca/en/environment-climate-change/services/evaluating-existing-substances/screening-assessment-aspergillus-awamori-strain-aspergillus-brasiliensis-strain.html))

### 59. Penicillium bilaiae

One of the better-supported entries: P. bilaiae is a real, commercial phosphate-solubilising seed inoculant with field evidence in wheat and beans. But AMIS's tropical crop list, temperature range ('cold-adapted', 10–30 °C) and pH are unsourced, and it wrongly presents the type strain ATCC 22348 as the commercial JumpStart strain.

ok 4 · partly 8 · wrong 0 · unsupported 10

- **partly** `type / taxonomy`: Family now Aspergillaceae
- **partly** `functions`: Phosphate solubilisation supported (field, product); 'pgpr'/root stimulation not separately shown ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC204184/))
- **partly** `benefits`: Organic acids and P availability ok; wheat supported; canola and root stimulation not verified here ([source](https://en.wikipedia.org/wiki/Penicillium_bilaiae))
- **partly** `application`: Seed treatment supported; soil drench no source found ([source](https://pse.agriculturejournals.cz/pdfs/pse/2015/03/05.pdf))
- **partly** `drying_method / carrier`: Indian product is a wettable powder; drying method not stated ([source](https://pse.agriculturejournals.cz/pdfs/pse/2015/03/05.pdf))
- **partly** `activation / propagation`: Applied as seed treatment from commercial powder (ok); 'cool water' and 'PB-50' no source found
- **partly** `strains`: ATCC 22348 is the TYPE strain (USSR soil), not shown to be the JumpStart strain; Novozymes products use other strains (e.g. 201, 208); PMRA claim and RS7B no source found ([source](https://www.atcc.org/products/22348))
- **partly** `notes`: JumpStart is a real product line; cold adaptation and highland advice no source found

### 60. Clonostachys rosea

AMIS's taxonomy and main use (Botrytis control) are right, but its strain list scrambles the facts: Prestop is J1446 (not IK726), IK726 is a Danish research strain and ACM941 is Canadian, not NZ. The real product label is much broader (root rots, many crops, drench and seed uses) than AMIS shows, and temperature/pH and most handling numbers have no source.

ok 7 · partly 9 · wrong 1 · unsupported 23

- **partly** `documentedCrops`: Label covers vegetables (tomato, pepper incl. chili), ornamentals and flowering plants; orchid not specifically verified ([source](https://www3.epa.gov/pesticides/chem_search/ppls/064137-00013-20211216.pdf))
- **partly** `benefits`: Botrytis grey mould control, mycoparasitism and foliar biocontrol supported; volatile compound production not checked ([source](https://agriculture.canada.ca/en/science/agriculture-and-agri-food-research-centres/pest-management-centre/pesticide-risk-reduction-pest-management-centre/integrated-pest-management-projects/evaluation-clo1-management-grey-mold-greenhouse-tomato))
- **partly** `application`: Foliar spray supported; label also drench, media incorporation, seed/rhizome dip; post-harvest only as 'storage diseases' of some crops ([source](https://www3.epa.gov/pesticides/chem_search/ppls/064137-00013-20211216.pdf))
- **partly** `uv_resistance`: UV-B reduced its antagonism to Botrytis on strawberry leaves - suggests UV sensitivity, not 'medium' ([source](https://agris.fao.org/search/en/records/65e01cc7b766d82b18041efc))
- **partly** `temp`: Grows at 10 °C and well at 25 °C; optimum and max not found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6262169))
- **partly** `storage_conditions`: Label: store in a cool, dry place, avoid overheating; refrigeration not required by US label ([source](https://www3.epa.gov/pesticides/chem_search/ppls/064137-00013-20211216.pdf))
- **partly** `storage_temp`: Label says cool, dry; no <4 °C requirement ([source](https://www3.epa.gov/pesticides/chem_search/ppls/064137-00013-20211216.pdf))
- **partly** `notes`: Botrytis antagonist supported; strawberry and ornamentals on label; grapes not verified ([source](https://www3.epa.gov/pesticides/chem_search/ppls/064137-00013-20211216.pdf))
- **wrong** `strains`: Prestop is strain J1446 (ex Gliocladium catenulatum), not IK726; IK726 is a Danish research strain from barley roots; ACM941 is from Agriculture and Agri-Food Canada, not Landcare Research NZ; J1446 is the commercial Prestop strain, not a 'mycoparasitism model strain' from SLU ([source](https://www3.epa.gov/pesticides/chem_search/ppls/064137-00013-20211216.pdf))
- **partly** `safety_warning`: Low risk (RG1); label requires respirator and warns of sensitisation ([source](https://www3.epa.gov/pesticides/chem_search/ppls/064137-00013-20211216.pdf))

### 61. Sinorhizobium meliloti (now Ensifer meliloti (Dangeard 1926) Young 2003 (Sinorhizobium meliloti is used when Sinorhizobium is kept as a separate genus))

AMIS uses an older genus name (LPSN now prefers Ensifer meliloti). Its crop list is wrong: this species nodulates alfalfa, sweet clover and black medic, not groundnut or soybean, and true clovers (Trifolium) need R. leguminosarum. Strain list errors: 1021 is a streptomycin-resistant derivative of SU47 (= RCR 2011), not the type strain ATCC 9930; Nitragin Gold's strain is not stated. Temperature/pH and survival numbers are unsupported.

ok 7 · partly 8 · wrong 2 · unsupported 24

- **partly** `latin`: LPSN correct name Ensifer meliloti; Sinorhizobium meliloti still common usage ([source](https://lpsn.dsmz.de/species/sinorhizobium-meliloti))
- **partly** `genus`: Ensifer (Sinorhizobium in common use) ([source](https://lpsn.dsmz.de/species/sinorhizobium-meliloti))
- **wrong** `documentedCrops`: alfalfa, sweet clover, black medic; NOT groundnut or soybean ([source](https://animalrangeextension.montana.edu/forage/documents/legume%20inoculation.pdf))
- **partly** `benefits`: alfalfa nodulation ok; 'stress tolerance' and 'high N fixation' unquantified ([source](https://biosolutions.novozymes.com/sites/default/files/field_media_document/2021-05/Nitragin%20Gold%20Alfalfa%20USA%20SpecLabel_0.pdf))
- **partly** `temp`: type strain grows 25–37 °C, not at 10 or 41 °C; min 15 unsupported ([source](https://bacdive.dsmz.de/strain/13546))
- **partly** `ph`: acid-sensitive; stops growing around pH 5.5 (extension); no full range ([source](https://animalrangeextension.montana.edu/forage/documents/legume%20inoculation.pdf))
- **partly** `source`: soil and alfalfa root nodules ([source](https://bacdive.dsmz.de/strain/13546))
- **partly** `carrier`: peat used; Nitragin Gold uses clay ([source](https://biosolutions.novozymes.com/sites/default/files/field_media_document/2021-05/Nitragin%20Gold%20Alfalfa%20USA%20SpecLabel_0.pdf))
- **partly** `notes`: alfalfa specialist ok; 'clover' wrong for true clovers (Trifolium) – sweet clover only ([source](https://animalrangeextension.montana.edu/forage/documents/legume%20inoculation.pdf))
- **wrong** `strains`: type strain is ATCC 9930 = USDA 1002; 1021 is a streptomycin-resistant derivative of SU47 (genome sequenced); RCR 2011 is SU47 itself, not verified as Nitragin Gold strain ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC55546))

### 62. Mesorhizobium ciceri

Identity and chickpea host are correct and it is harmless, but AMIS lists groundnut as a documented crop, which is wrong (chickpea only). The type strain is UPM-Ca7 from Spain, not 'CP-31 ICARDA'; ICC 4 not verified. BacDive shows the type strain does not grow at 37 °C, so AMIS's max of 40 °C and 'semi-arid adaptation' are unsupported.

ok 9 · partly 4 · wrong 3 · unsupported 25

- **partly** `taxonomy`: Hyphomicrobiales ok; LPSN family now Bartonellaceae (Phyllobacteriaceae widely used) ([source](https://lpsn.dsmz.de/species/mesorhizobium-ciceri))
- **wrong** `documentedCrops`: chickpea only; not groundnut ([source](https://www.montana.edu/extension/pspp/documents/Chickpea%20Production.pdf))
- **partly** `benefits`: chickpea nodulation ok; semi-arid adaptation unsupported ([source](https://www.lallemandplantcare.com/wp-content/uploads/2023/07/LALFIX-PEAT-Chickpea_Specimen-Label-US-EN_07-2023.pdf))
- **wrong** `temp`: type strain grows 22–30 °C, no growth at 37 °C; AMIS max 40 °C not supported ([source](https://bacdive.dsmz.de/strain/157996))
- **partly** `source`: soil and chickpea nodules ([source](https://bacdive.dsmz.de/strain/157996))
- **partly** `notes`: chickpea specialist and avoid high N ok; 'sugar water' sticker and 'dry season cropping' claims not checked ([source](https://www.lallemandplantcare.com/wp-content/uploads/2023/07/LALFIX-PEAT-Chickpea_Specimen-Label-US-EN_07-2023.pdf))
- **wrong** `strains`: type strain is UPM-Ca7 (= ATCC 51585, DSM 11540) from Spain, not 'CP-31 ICARDA'; ICC 4 not verified ([source](https://lpsn.dsmz.de/species/mesorhizobium-ciceri))

### 63. Cellulomonas fimi

Identity, gram type and taxonomy are correct, and C. fimi is a genuine, low-risk (RG1) cellulose degrader - but only as a lab model; no compost/field trial, product or crop use was found, so those roles are lab-only or unsupported. It degrades cellulose, not lignin; the optimum is ~28 °C; and the isolation source is soil, not compost.

ok 5 · partly 7 · wrong 0 · unsupported 28

- **partly** `type`: Bacterium; an actinomycete (Actinomycetota), not a classic branching 'actinomycete' morphologically - it is a rod ([source](https://bacdive.dsmz.de/strain/2352))
- **partly** `functions`: compost_activator: plausible (strong cellulase) but no compost trial found - lab only; pgpr: no source found ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC91384))
- **partly** `benefits`: Cellulase complex / lignocellulose (cellulose) breakdown: ok (lab/model organism). 'Lignocellulose' overstates it - C. fimi degrades cellulose, not lignin. Composting accelerator: not shown in trials ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC91384))
- **partly** `temp`: Optimum ~28 °C; grows ~28-41 °C; AMIS min 15/opt 30/max 40 is roughly plausible but the validated optimum is 28 °C ([source](https://bacdive.dsmz.de/strain/2352))
- **partly** `oxygen`: Mostly aerobic; some records list facultative anaerobe. AMIS 'aerobic' is acceptable ([source](https://bacdive.dsmz.de/strain/2352))
- **partly** `source`: Soil (BacDive); AMIS says 'compost' - not the documented isolation source ([source](https://bacdive.dsmz.de/strain/2352))
- **partly** `strains`: ATCC 484 is the type strain (ok) and a cellulase reference (ok). 'NRS 279' high exoglucanase producer not verified ([source](https://bacdive.dsmz.de/strain/2352))

### 64. Cytophaga hutchinsonii

Identity, gram type, oxygen and taxonomy are all correct, and it is a genuine low-risk (RG1) cellulose degrader - but only documented in the lab, so the crop list and compost roles are unsupported. The temperature range is overstated (no growth at 10 or 37 °C per BacDive), and pH/shelf-life/fermentation numbers have no source.

ok 8 · partly 5 · wrong 0 · unsupported 27

- **partly** `functions`: compost_activator: plausible (cellulose degrader) but lab only; pgpr: no source found ([source](https://bacmap.wishartlab.com/organisms/366))
- **partly** `benefits`: Pure cellulose degrader: ok (lab); gliding bacterium: ok. Humus formation / C:N balancing: not shown in trials ([source](https://bacmap.wishartlab.com/organisms/366))
- **partly** `temp`: Grows ~22-30 °C, no growth at 37 °C; AMIS min 10/opt 25/max 35 overstates both ends (no growth at 10 or 37 °C in BacDive) ([source](https://bacdive.dsmz.de/strain/3767))
- **partly** `notes`: 'Difficult to formulate / best as fresh liquid' is plausible for a fragile gliding bacterium but no source found
- **partly** `strains`: ATCC 33406 is the type strain (ok, genome-sequenced). 'MX3 alkaline soil isolate' not verified ([source](https://bacdive.dsmz.de/strain/3767))

### 65. Pochonia chlamydosporia

Name, family and main role (parasite of root-knot and cyst nematode eggs) are correct. The strain list is wrong or unsupported (no source ties 'Pc-10' to MeloCon WG, and VC1/IVIA was not confirmed), and the crop list, temperature/pH and all shelf-life and fermentation numbers have no source. Product and field evidence could not be checked because the web-search budget ran out.

ok 10 · partly 4 · wrong 1 · unsupported 25

- **partly** `benefits`: Root-knot egg parasitism, cyst nematode control and soil saprophyte: supported. 'No re-entry interval': no source found ([source](https://en.wikipedia.org/wiki/Pochonia_chlamydosporia))
- **wrong** `strains`: No source found for VC1 at IVIA. The Pc-10 found is a research isolate used in snail-egg studies; no source links it to MeloCon WG (MeloCon is not a Pochonia product in any source found). ([source](https://en.wikipedia.org/wiki/Pochonia_chlamydosporia))
- **partly** `soil_survival_days`: Long survival in soil via dictyochlamydospores is documented; the 180-day figure is unsourced ([source](https://en.wikipedia.org/wiki/Pochonia_chlamydosporia))
- **partly** `drought_resistance`: Source: tolerates water potentials far below those limiting plant growth (suggests high) ([source](https://en.wikipedia.org/wiki/Pochonia_chlamydosporia))
- **partly** `notes`: Needs nematode eggs to act: consistent with egg-parasite biology; timing advice unsourced ([source](https://en.wikipedia.org/wiki/Pochonia_chlamydosporia))

### 66. Purpureocillium lilacinum

Name, family and nematode-control role are correct, and strain 251 is a real EU-approved strain. The most serious error is safety: AMIS gives no warning, but this fungus is TRBA 460 risk group 2 and a recognised (emerging) human pathogen causing eye, lung and skin infections, so farmers need PPE and immunocompromised people should avoid it. Other numbers (shelf life, fermentation, UV) are unsupported, the temperature minimum is too high (growth from 8°C), and the PL11 product name/company is not confirmed.

ok 11 · partly 8 · wrong 2 · unsupported 19

- **partly** `benefits`: Root-knot egg parasite: supported. Hatching inhibition not checked. 'Wide soil range': widely found in soils ([source](https://en.wikipedia.org/wiki/Purpureocillium_lilacinum))
- **partly** `application`: Soil spray, drench, drip irrigation supported; 'compost' not found ([source](https://sitem.herts.ac.uk/aeru/bpdb/Reports/1400.htm))
- **partly** `temp`: Culture: 8–38°C, optimum 26–30°C (min too high in AMIS) ([source](https://en.wikipedia.org/wiki/Purpureocillium_lilacinum))
- **partly** `ph`: Wide pH tolerance reported, but no numeric range found ([source](https://en.wikipedia.org/wiki/Purpureocillium_lilacinum))
- **partly** `documentedCrops`: Tomato and pepper supported (strain 251/PL11); banana falls under 'tropical fruit' (strain 251) — not crop-specific ([source](https://sitem.herts.ac.uk/aeru/bpdb/Reports/1400.htm))
- **partly** `strains`: Strain 251 by Prophyta is correct (company later Bayer, not BASF per sources found: BPDB lists Prophyta). PL11 products per BPDB are Nemaclean (Bayer/Certis/Belchim); 'MeloCon/PL Plus' link not confirmed. ATCC 36031: not checked ([source](https://sitem.herts.ac.uk/aeru/bpdb/Reports/1400.htm))
- **partly** `heat_resistance`: Grows up to 38°C (high for a biocontrol fungus) — relevant to human infection risk ([source](https://en.wikipedia.org/wiki/Purpureocillium_lilacinum))
- **wrong** `propagation_difficulty`: Farm propagation should not be advised for a risk group 2 organism ([source](https://eco-compliance-alexandrina.atlassian.net/wiki/download/attachments/2793004/TRBA-460-7.pdf?api=v2))
- **partly** `notes`: 'Broad pH tolerance, easy to use in any soil' partly supported; omits the human-infection risk ([source](https://en.wikipedia.org/wiki/Purpureocillium_lilacinum))
- **wrong** `safety_warning`: A clear warning is REQUIRED: TRBA 460 risk group 2; recognised opportunistic human pathogen (eye, lung, skin infections), grows at body temperature ([source](https://eco-compliance-alexandrina.atlassian.net/wiki/download/attachments/2793004/TRBA-460-7.pdf?api=v2))

### 67. Hirsutella rhossiliensis

Only the name and family could be confirmed. No commercial product was found, so AMIS's shelf-life, storage and 'apply fresh liquid' product advice and its long tropical crop list appear invented; strains ATCC 74158 and HR-3 and the cyst-nematode specialist claims could not be checked (web-search budget ran out).

ok 7 · partly 2 · wrong 0 · unsupported 31

- **partly** `functions`: Genus includes nematode pathogens; species data not checked ([source](https://en.wikipedia.org/wiki/Hirsutella))
- **partly** `source`: Genus: pathogens of soil nematodes, insects, mites ([source](https://en.wikipedia.org/wiki/Hirsutella))

### 68. Arthrobacter globiformis

Safety is fine here: Arthrobacter globiformis is a harmless risk group 1 soil actinomycete. The main errors are that AMIS calls it 'cryophilic' with a 20 C optimum while the type strain is cultivated at 30 C (mesophilic, cold-tolerant), and its PGPR/biocontrol roles are unsupported - only heavy-metal tolerance and chromium reduction have lab backing. No registered product or documented crop use was found and all numeric fields are unsourced.

ok 6 · partly 5 · wrong 1 · unsupported 29

- **partly** `type`: A bacterium, but specifically an actinomycete (Actinomycetota) ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-20124))
- **partly** `functions`: Bioremediation (Cr reduction) and metal tolerance supported at lab level; PGPR and biocontrol not verified ([source](https://link.springer.com/content/pdf/10.1186/1471-2180-6-5.pdf))
- **partly** `benefits`: Heavy-metal tolerance and chromium reduction are genuine lab traits; 'cold-adapted PGPR' and soil-structure claims not supported ([source](https://link.springer.com/content/pdf/10.1186/1471-2180-6-5.pdf))
- **wrong** `temp`: Type strain cultured at 30 C; mesophilic/cold-tolerant, not cryophilic with 20 C optimum as AMIS implies ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-20124))
- **partly** `notes`: Heavy-metal bioremediation plausible; 'cryophilic / highland-only' framing not supported by culture data ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-20124))
- **partly** `strains`: ATCC 8010 is the type strain (correct, Cr-reduction studies); B6 not independently verified ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-20124))

### 69. Stenotrophomonas maltophilia

AMIS's internal notes correctly flag BSL-2 and soil-only use, but it leaves the formal safety_warning field empty - a serious gap for a risk group 2 multidrug-resistant opportunistic pathogen that has also been found on leafy greens. Beneficial traits are lab-level only with no product, beneficial and pathogenic strains cannot be told apart, and all numeric fields are unsourced.

ok 6 · partly 4 · wrong 1 · unsupported 29

- **partly** `functions`: Biocontrol, nematode control, P solubilisation reported in lab studies; beneficial vs pathogenic strains not distinguishable; no field/product evidence ([source](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2015.00241/pdf))
- **partly** `benefits`: Antifungal volatiles and wide substrate range are genuine traits; nematicide and P solubilisation only lab-level ([source](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2015.00241/pdf))
- **partly** `notes`: Internal notes (BSL-2, soil-only, professional use) are correct, but the top-level safety_warning field is empty - inconsistent ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-50170))
- **partly** `strains`: K279a is a genome-sequenced clinical strain (ATCC/type-related) - a BSL-2 clinical reference, not an agricultural one; MK2 (UPM) not verified ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-50170))
- **wrong** `safety_warning`: AMIS gives no safety_warning; needed: risk group 2 multidrug-resistant opportunistic pathogen, do not use on food crops, possible foodborne exposure on leafy greens ([source](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2015.00241/pdf))

### 70. Chryseobacterium indologenes

AMIS treats this as a harmless auxin-producing root stimulant and gives no safety warning, but Chryseobacterium indologenes is a risk group 2 emerging multidrug-resistant opportunistic hospital pathogen whose type strain came from a human patient - a clear handling warning is needed. Its IAA/root-promotion traits are lab-level only, there is no product or documented crop use, and all numeric fields are unsourced.

ok 6 · partly 4 · wrong 1 · unsupported 30

- **partly** `functions`: IAA/indole production and protease are reported traits; no field or product evidence ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-16777))
- **partly** `benefits`: IAA/indole production genuine; 'soil microbiome diversity' is vague and unsupported ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-16777))
- **partly** `notes`: IAA/root-stimulation note plausible at lab level; no safety caution given ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-16777))
- **partly** `strains`: ATCC 29803 indole reference plausible; the type strain was isolated from a human (trachea) and is risk group 2, not a benign ag strain; IG3 not verified ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-16777))
- **wrong** `safety_warning`: AMIS gives no safety_warning; needed: risk group 2 emerging multidrug-resistant opportunistic pathogen, handle with care, not for food crops ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7032597/))

### 71. Phyllobacterium brassicacearum

Name and type strain STM 196 are correct and the organism is risk group 1. Almost everything else is unsupported: the crop list (chili, cucumber, okra, tomato, etc.), all temperature/pH values, survival and shelf-life numbers, and the claim of a farm product; no commercial product was found. The 'NRRL B-24284 type strain' entry is not among LPSN's type-strain numbers (CFBP 5551, LMG 22836, STM 196).

ok 5 · partly 4 · wrong 0 · unsupported 32

- **partly** `taxonomy`: Hyphomicrobiales ok; LPSN family now Bartonellaceae ([source](https://lpsn.dsmz.de/species/phyllobacterium-brassicacearum))
- **partly** `oxygen`: aerobic only as a BacDive prediction ([source](https://bacdive.dsmz.de/strain/168611))
- **partly** `propagation_gram_type`: Gram-negative (prediction; genus is Gram-negative Alphaproteobacteria) ([source](https://bacdive.dsmz.de/strain/168611))
- **partly** `strains`: STM 196 is the type strain (= CFBP 5551 = LMG 22836) – ok; NRRL B-24284 not listed as a type-strain number ([source](https://lpsn.dsmz.de/species/phyllobacterium-brassicacearum))

### 72. Variovorax paradoxus

Safety is fine: Variovorax paradoxus is a harmless risk group 1 soil bacterium. Its headline traits (ACC deaminase drought tolerance, quorum quenching, herbicide degradation) are genuine but only lab/greenhouse-level, with no registered product and only lettuce with pot-trial support. All numeric handling fields are unsourced.

ok 7 · partly 5 · wrong 0 · unsupported 29

- **partly** `documentedCrops`: Lettuce has pot/greenhouse support; other AMIS crops unsupported ([source](https://link.springer.com/article/10.1007/s42729-026-03299-1))
- **partly** `functions`: Stress tolerance (ACC deaminase) and biocontrol (quorum quenching) supported at lab/greenhouse level; no field/product ([source](https://link.springer.com/article/10.1007/s42729-026-03299-1))
- **partly** `benefits`: ACC deaminase/drought tolerance and quorum quenching are genuine traits; herbicide degradation reported for some strains ([source](https://link.springer.com/article/10.1007/s42729-026-03299-1))
- **partly** `notes`: ACC deaminase / post-herbicide recovery plausible at lab/greenhouse level ([source](https://link.springer.com/article/10.1007/s42729-026-03299-1))
- **partly** `strains`: S110 = ATCC BAA-1882 genome-sequenced quorum-quenching strain plausible; 5C-2 is a Glick-lab ACC deaminase strain - plausible but not independently verified here ([source](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1116147/pdf))

### 73. Sphingomonas paucimobilis

AMIS frames this as a tough, UV-resistant soil stabiliser and gives no safety warning, but Sphingomonas paucimobilis is a risk group 2 opportunistic pathogen (the most common infecting Sphingomonas, type strain from a hospital respirator), so a handling warning is needed. Its stress-tolerance and bioremediation traits are genuine but lab-level, the UV-resistance rating is unsourced, and there is no product or documented crop use.

ok 6 · partly 4 · wrong 1 · unsupported 30

- **partly** `functions`: Stress tolerance and bioremediation reported at lab level; general 'pgpr' not verified; no field/product ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-1098))
- **partly** `benefits`: Tough sphingolipid membrane and oligotrophic survival are genuine; UV-resistance claim plausible but not sourced here ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-1098))
- **partly** `notes`: UV-tolerance/soil-stabiliser framing plausible biologically but unsourced; no safety caution given ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-1098))
- **partly** `strains`: ATCC 29837 is the type strain (from a hospital respirator, risk group 2) - not a benign reference; EY2396 PAH-degrading isolate plausible but not verified ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-1098))
- **wrong** `safety_warning`: AMIS gives no safety_warning; needed: risk group 2 opportunistic pathogen (type strain from a hospital respirator), handle with care ([source](https://cambridge.org/core/journals/infection-control-and-hospital-epidemiology/article/clinical-features-and-treatment-outcomes-of-infections-caused-by-sphingomonas-paucimobilis/3921BAD7FA6FF2184E8C20555819EC9D))

### 74. Micromonospora sp. (now Micromonospora (genus; species not specified))

The genus is real and has genuine greenhouse evidence (induced resistance in tomato, nodulation help in alfalfa), but AMIS names no species, so most precise claims are untethered. Key errors: Micromonospora is mesophilic, not 'thermophilic'; it does NOT fix nitrogen (it helps Rhizobium); the 'mycorrhizal/AMF symbiont' claim is unsupported; and ATCC 27029 (M. aurantiaca) is not a gentamicin producer. The 9-crop list is unsupported.

ok 5 · partly 6 · wrong 1 · unsupported 28

- **partly** `latin`: Only genus given ('Micromonospora sp.'); valid genus but no species
- **partly** `type`: Bacterium, specifically an actinomycete
- **partly** `functions`: antifungal/biocontrol: ok (greenhouse ISR + antifungal); mycorrhizal: unsupported (it helps Rhizobium nodulation, not mycorrhiza) ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC4556977))
- **partly** `benefits`: Aminoglycoside antibiotics (gentamicin): ok for specific species; 'nodule interior colonist': ok. 'Symbiont of AMF': unsupported - the documented link is to Rhizobium nodules, and Micromonospora does NOT fix nitrogen itself ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2015.01341/full))
- **partly** `source`: Soil, sediments and nodules; 'compost' not a documented primary source ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2015.01341/full))
- **wrong** `notes`: 'Thermophilic actinomycete' is wrong - Micromonospora species are mostly mesophilic. The nodule-interior/Rhizobium synergy point is correct (greenhouse), but it is NOT a nitrogen fixer and the AMF link is unsupported ([source](https://www.frontiersin.org/articles/10.3389/fmicb.2015.01341/full))
- **partly** `strains`: M. aurantiaca ATCC 27029 is a real type strain, but it is NOT a gentamicin producer (gentamicin comes from M. purpurea/M. echinospora). M. endolithica NBRC 100505 as a nodule-endophyte reference is not verified ([source](https://patents.google.com/patent/US3091572))

### 75. Nocardia asteroides

SAFETY: Nocardia asteroides is a risk-group-2 / BSL-2 opportunistic human pathogen (the cause of nocardiosis) and does not belong on a list of beneficial farm microbes; AMIS correctly flags BSL-2 and 'never propagate at farm level', but should rate the risk 'high' and exclude farm application entirely. The documented crops and biocontrol/pgpr functions are wrong/unsupported; only hydrocarbon degradation by some strains is a real (lab) property. The name is also historic: the 'N. asteroides complex' has been split into several species.

ok 7 · partly 5 · wrong 4 · unsupported 24

- **partly** `type`: Bacterium, specifically an actinomycete; and a human pathogen, not a benign farm microbe ([source](https://bacdive.dsmz.de/strain/10640))
- **wrong** `documentedCrops`: No crop use; listing it against cassava, sugarcane etc. is inappropriate for a human pathogen
- **wrong** `functions`: No evidence for 'biocontrol' or 'pgpr'; bioremediation (hydrocarbon degradation) is a lab property of some strains, not a farm function ([source](https://www.atcc.org/products/19247))
- **partly** `benefits`: Petroleum hydrocarbon degradation is documented for some Nocardia (lab); 'actinomycete antibiosis' not a safe farm benefit ([source](https://www.atcc.org/products/19247))
- **wrong** `application`: Should not be applied to compost or soil on farms; it is a BSL-2 pathogen ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-43757))
- **wrong** `pesticide_compat`: 'caution' understates the issue; this organism should not be deliberately used in the field at all
- **partly** `notes`: AMIS's own note correctly flags 'BSL-2', 'opportunistic pathogen in immunocompromised' and 'never propagate at farm level' - this is the key accurate part. But it should be classed risk group 2 (not merely 'caution') and ideally not be on a beneficial-microbe list at all ([source](https://bacdive.dsmz.de/strain/10640))
- **partly** `strains`: ATCC 19247 is the type strain (ok) and is avirulent in mouse models; GUH-2 is a real highly virulent reference strain used in pathogenesis research, which underlines that this species is a pathogen, not a farm input ([source](https://www.atcc.org/products/19247))
- **partly** `safety_warning`: AMIS does warn (BSL-2, opportunistic pathogen) which is correct and important, but the hazard warrants risk level 'high' and exclusion from farm use, not just 'caution' ([source](https://www.dsmz.de/collection/catalogue/details/culture/DSM-43757))

### 76. Piriformospora indica (now Serendipita indica)

AMIS uses an outdated name and its 'latin' field ('Sebacinales sp.') is wrong; the species is Serendipita indica. Its biggest factual error is calling it an obligate endophyte that cannot be grown without a host: it grows readily in pure culture. Claims that it colonises all plants, the tropical crop list and the product names are unsupported.

ok 4 · partly 7 · wrong 4 · unsupported 25

- **wrong** `latin`: Should be Serendipita indica (syn. Piriformospora indica), not 'Sebacinales sp.' ([source](https://nzor.org.nz/names/3cf8c33a-4319-4072-979c-ed19e81676ea))
- **wrong** `genus`: Genus is now Serendipita ([source](https://nzor.org.nz/names/3cf8c33a-4319-4072-979c-ed19e81676ea))
- **partly** `functions`: Growth promotion and disease resistance shown in pot/lab work; 'mycorrhizal' and 'pgpr' labels not accurate (root endophyte, not bacterium); field evidence not checked ([source](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2017.00629/full))
- **partly** `benefits`: Growth promotion and induced resistance shown in barley; 'colonises without host specificity' overstated (broad host range) ([source](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2017.00629/full))
- **partly** `temp`: ATCC culture temperature 30 °C; AMIS opt 28 plausible, min/max no source ([source](https://www.atcc.org/products/204458))
- **partly** `fermentation`: Liquid culture on complete/Kaefer-type medium is used in labs (28-30 °C); durations not checked ([source](https://plantmethods.biomedcentral.com/articles/10.1186/s13007-020-00584-7))
- **wrong** `propagation_method`: It is NOT an obligate endophyte: it grows axenically in culture media without a host plant ([source](https://plantmethods.biomedcentral.com/articles/10.1186/s13007-020-00584-7))
- **partly** `propagation_difficulty`: Needs sterile lab culture, but host plants are not required ([source](https://plantmethods.biomedcentral.com/articles/10.1186/s13007-020-00584-7))
- **partly** `source`: Isolated from rhizosphere soil of desert shrubs in the Thar Desert, India ([source](https://www.atcc.org/products/204458))
- **wrong** `notes`: 'Colonises all plant species' is overstated; no source for universality ([source](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2017.00629/full))
- **partly** `strains`: DSM 11827 is the type strain (= ATCC 204458, END1) - correct; DSMZ is a culture collection, not a product maker; products 'Inocul-8/RhizoVital Pi' and strain 'Pi-EF' not verified ([source](https://www.atcc.org/products/204458))

### 77. Pythium oligandrum

AMIS correctly explains that P. oligandrum is an oomycete mycoparasite that makes oligandrin, but still types it as 'Fungi'. The strain detail is incomplete (US-registered Polyversum strain is DV 74, ATCC 38472), the 'cold-adapted' claim and temperature range have no source, and the tropical crop uses (durian, cocoa) are unsupported.

ok 8 · partly 5 · wrong 1 · unsupported 27

- **wrong** `type`: Oomycete (Stramenopila), not a fungus ([source](https://www.baua.de/DE/Angebote/Regelwerk/TRBA/TRBA-460.html))
- **partly** `benefits`: Mycoparasitism and oligandrin/defence induction supported; Phytophthora root rot control in durian/cocoa/pepper not sourced ([source](https://www3.epa.gov/pesticides/chem_search/reg_actions/registration/fs_PC-028816_07-May-07.pdf))
- **partly** `application`: Soil/seed/spray uses on US registration; root dip and seedling-tray specifics not checked ([source](https://www3.epa.gov/pesticides/chem_search/reg_actions/registration/fs_PC-028816_07-May-07.pdf))
- **partly** `propagation_notes`: Polyversum by Biopreparaty is correct; 'cold-adapted' unsupported ([source](https://www3.epa.gov/pesticides/chem_search/reg_actions/registration/fs_PC-028816_07-May-07.pdf))
- **partly** `notes`: Mycoparasitism and oligandrin correct; BSL-1 consistent with TRBA 460 RG1; Malaysian durian nursery use not sourced ([source](https://www3.epa.gov/pesticides/chem_search/reg_actions/registration/fs_PC-028816_07-May-07.pdf))
- **partly** `strains`: Polyversum by Biopreparaty is right, but the US-registered strain is DV 74 (ATCC 38472); 'only registered product' and EU registration of M1 not verified ([source](https://www3.epa.gov/pesticides/chem_search/reg_actions/registration/fs_PC-028816_07-May-07.pdf))

### 78. Lysobacter enzymogenes

Safety is fine: Lysobacter enzymogenes is a harmless risk group 1 soil bacterium, and its biocontrol story (HSAF antibiotic, chitin/glucan-lysing enzymes, gliding motility, activity against Pythium and Phytophthora) is genuine - but mostly at lab/greenhouse level with no registered product or documented field crop use. The reference strains C3 (ATCC 29488) and OH11 are correct. All numeric handling fields are unsourced.

ok 7 · partly 4 · wrong 0 · unsupported 30

- **partly** `functions`: Antifungal/biocontrol supported at lab/greenhouse level; no registered product ([source](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1116147/pdf))
- **partly** `benefits`: HSAF antibiotic, chitin/glucan-lysing enzymes and gliding motility are genuine; Pythium suppression shown mainly in lab/greenhouse ([source](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1116147/pdf))
- **partly** `notes`: HSAF antifungal activity is genuine; 'constitutive, active immediately after rehydration' detail not verified ([source](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1116147/pdf))
- **partly** `strains`: C3 = ATCC 29488 (HSAF/Pythium model) and OH11 (genome-sequenced, high HSAF, China) are correct research strains ([source](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1116147/pdf))

### 79. Trichoderma virens

AMIS's T. virens record is one of the better ones: name history, GL-21/SoilGard strain, drench use and the 12-month/3-month shelf-life figures match the EPA label. Errors: gliotoxin is strain-specific and is a toxin (AMIS calls it a mild irritant and encourages farm propagation), temperature and pH values have no source, and most listed tropical crops are unsupported.

ok 8 · partly 11 · wrong 0 · unsupported 22

- **partly** `documentedCrops`: Label covers ornamentals and food crops broadly (incl. vegetables); specific tropical tree crops (durian, rubber, jackfruit etc.) unsupported ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))
- **partly** `benefits`: Rhizoctonia and Pythium antagonism supported; gliotoxin production is strain-specific (Q strains only) ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10100780/))
- **partly** `shelf_life`: Label: unopened bag up to 1 year at room temperature (powder/granule 12 months OK); liquid/freeze-dried no source ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))
- **partly** `shelf_life_opened`: Label: use opened package within 3 months (powder 3 months OK) ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))
- **partly** `storage_conditions`: Label: cool, dry place, preferably refrigerated; keep sealed from moisture ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))
- **partly** `storage_temp`: Label prefers refrigeration but allows room temperature (70 °F) ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))
- **partly** `avoid_with`: Label: do not apply chemical soil fungicides at the same time; wait at least 2 weeks after application ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))
- **partly** `pesticide_compat`: Label: no chemical soil fungicides at application; later use OK after 2 weeks ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))
- **partly** `notes`: 'Gliotoxin active in commercial product' not verified for GL-21 ([source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10100780/))
- **partly** `strains`: GL-21 SoilGard/GlioGard by Certis, EPA registered - correct; Tv-1291 not verified ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))
- **partly** `safety_warning`: Label warning needed: CAUTION, eye irritant, respirator and sensitisation; AMIS only mentions mild eye irritation in notes ([source](https://www3.epa.gov/pesticides/chem_search/ppls/070051-00003-20170227.pdf))

### 80. Consortium: EM-1 Base (now EM-1 / 'Effective Microorganisms' (trademarked commercial microbial mixture, EMRO Japan))

AMIS describes the EM-1 product and its activation recipe correctly, but overstates what it does: a 4-year Swiss field trial with sterilised-EM controls found no effect of the EM microbes on yield or soil life, and N-fixation, P-solubilisation and biocontrol claims are unsupported. Temperature/pH ranges (pH 5–8) are wrong for an acid ferment (pH ~3.5), the Lactobacillus is usually L. casei rather than L. plantarum, and serial re-propagation from AEM is not supported.

ok 5 · partly 7 · wrong 2 · unsupported 7

- **partly** `functions`: Compost/bokashi starter (product use) ok; controlled field trial found no microbial effect on yield or soil biology; N fixation, P solubilisation, antifungal/biocontrol not shown for the product ([source](http://orgprints.org/9691/1/9691_Mayer_Vortrag.pdf))
- **partly** `benefits`: Composition ok; 'broad-spectrum soil enhancement' not supported by controlled field trial ([source](http://orgprints.org/9691/1/9691_Mayer_Vortrag.pdf))
- **partly** `application`: Bokashi and 1:100 soil dilution match product instructions; 1:500 foliar not checked ([source](https://www.teraganix.com/products/em-1-microbial-inoculant))
- **wrong** `temp / ph`: Not meaningful for a mixture; the product itself is an acid ferment around pH 3.2–3.8, far below AMIS's pH 5–8 ([source](https://www.teraganix.com/products/em-1-microbial-inoculant))
- **partly** `oxygen`: Mixed; anaerobic acid ferment
- **wrong** `source`: Manufactured product (molasses ferment), not a compost isolate ([source](https://emrojapan.com/em/what/))
- **partly** `shelf_life / shelf_life_temps / viability_rate`: 12 months from manufacture is stated for a similar EM-type product (TeraGanix); other numbers no source found ([source](https://www.teraganix.com/products/em-1-microbial-inoculant))
- **partly** `notes`: R. palustris and S. cerevisiae typical; the Lactobacillus is usually given as L. casei; adoption figures not checked ([source](https://en.wikipedia.org/wiki/Effective_microorganism))
- **partly** `safety_warning`: Product low risk; add hygiene advice for home activation (open ferments can be contaminated) ([source](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-23.pdf))

### 81. Mortierella alpina

M. alpina is an industrial fungus (arachidonic acid oil), not a farm inoculant: no registered farm product or field evidence was found, so AMIS's functions, 20-crop list, application methods and 'commercial powder products' advice are unsupported. Taxonomy and the low-risk status (TRBA 460 RG1) are right; strain IDs could not be verified.

ok 7 · partly 2 · wrong 0 · unsupported 30

- **partly** `benefits`: Lipid (arachidonic acid) production is real but industrial, not a farm benefit; P solubilisation, microbiome enhancement and 'hosts beneficial endobacteria' unsupported for M. alpina ([source](https://en.wikipedia.org/wiki/Mortierella))
- **partly** `notes`: Arachidonic acid production by M. alpina supported; 'soil-improving biofertiliser' unsupported; phylum Mucoromycota OK ([source](https://en.wikipedia.org/wiki/Mortierella))

### 82. Mortierella elongata

AMIS is right that M. elongata hosts the endobacterium Mycoavidus cysteinexigens, but its farm claims (phosphate solubilisation, growth promotion, 20 tropical crops, 'commercial biofertiliser products emerging') have no source found and no registered product exists. The name may have changed to Linnemannia elongata (unconfirmed).

ok 4 · partly 5 · wrong 0 · unsupported 30

- **partly** `latin`: Name may now be Linnemannia elongata (not verified here)
- **partly** `genus`: Mortierella, possibly now Linnemannia (not verified)
- **partly** `benefits`: Hosting Mycoavidus cysteinexigens is correct; P solubilisation, plant growth promotion and soil structure claims not sourced ([source](https://lpsn.dsmz.de/species/mycoavidus-cysteinexigens))
- **partly** `notes`: Mycoavidus cysteinexigens host - correct (endobacterium described from a soil isolate of M. elongata); 'commercial biofertiliser products emerging' unsupported ([source](https://lpsn.dsmz.de/species/mycoavidus-cysteinexigens))
- **partly** `source`: Soil isolates documented; 'forest litter, rhizosphere' not specifically checked ([source](https://lpsn.dsmz.de/species/mycoavidus-cysteinexigens))

### 83. Lecanicillium lecanii (now Akanthomyces lecanii (per Kepler et al. 2017; 'Lecanicillium lecanii' still widely used and the genus split is disputed))

AMIS handles the name change reasonably and itself notes that Mycotal/Vertalec are other species, but its benefits (aphid/whitefly/thrips specialist) really belong to those related species; strict L. lecanii is mainly a soft-scale pathogen. Strains KV01, NCIM 1312 and 41185, the detailed rice-fermentation recipe, temperature/pH and shelf-life figures could not be sourced. Safety: risk group 1, low concern.

ok 8 · partly 7 · wrong 0 · unsupported 26

- **partly** `latin`: Older name; Akanthomyces lecanii since 2017 (disputed). AMIS's taxonomy note handles this reasonably ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC5729716))
- **partly** `genus`: Akanthomyces per Kepler 2017; Lecanicillium revived by some authors 2024 ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC11736260))
- **partly** `benefits`: Aphid/whitefly greenhouse control since late 1970s is real but by the species now called A. muscarius / L. longisporum; strict L. lecanii is mainly a soft-scale pathogen. Rust hyperparasite: no source found in this check ([source](https://en.wikipedia.org/wiki/Lecanicillium_lecanii))
- **partly** `source`: Mainly found on insects (soft scales); also soil ([source](https://en.wikipedia.org/wiki/Lecanicillium_lecanii))
- **partly** `documentedCrops`: Cucumber, pepper and ornamentals supported for the related product species (Mycotal); others not checked ([source](https://koppert.ca/mycotal-for-whitefly-control))
- **partly** `strains`: AMIS correctly warns that Mycotal is L. muscarium (Ve6) and Vertalec L. longisporum. No source found for KV01, NCIM 1312 or strain 41185 in this check. ([source](https://koppert.ca/mycotal-for-whitefly-control))
- **partly** `notes`: Taxonomy note is fair; sap-sucker claims really concern the related species; ≥75% RH threshold unsourced ([source](https://en.wikipedia.org/wiki/Lecanicillium_lecanii))
