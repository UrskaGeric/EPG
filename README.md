# Evolucijska in populacijska genetika: vaje / Evolutionary and Population Genetics: practicals

**Spletna knjiga z navodili / Online book: <https://urskageric.github.io/EPG/>**

[Slovenščina](#slovenščina) · [English](#english)

## Slovenščina

V tem repozitoriju je spletna knjiga z navodili za vaje pri predmetu Evolucijska in populacijska genetika (EPG).

| Vaja | Tema |
|---|---|
| 0 | [Vzpostavitev sistema: R, RStudio in Quarto](https://urskageric.github.io/EPG/E0/E0_uvod_R.html) (domače delo) |
| 0 | [Orodja za bioinformatike: Linux, WSL in Docker](https://urskageric.github.io/EPG/E0/E0_orodja.html) (neobvezno) |
| 1 | [Nadzor različic z Gitom in GitHubom](https://urskageric.github.io/EPG/E1/E1_nadzor_razlicic.html) |
| 2 | [Modeli in simulacije v populacijski genetiki](https://urskageric.github.io/EPG/E2/E2_simulacije.html) |
| 3 | [SNP-podatki, kontrola kakovosti in priprava genotipov s PLINK-om](https://urskageric.github.io/EPG/E3/E3_plink.html) |
| 3 | [Dodatek: posebnosti historičnih vzorcev (stara DNA)](https://urskageric.github.io/EPG/E3/E3_stara_dna.html) |
| 4 | Genetska raznolikost (kmalu) |
| 5 | Populacijska struktura in diferenciacija v prostoru (kmalu) |
| 6 | Sorodnost, inbriding, ROH in efektivna velikost (kmalu) |

### Podatki (datoteka VCF s SNP-ji)

Podatki so preveliki, da bi bili med datotekami repozitorija. Najdete jih pod [**Releases**](https://github.com/UrskaGeric/EPG/releases) (desno na strani repozitorija):

- [**E3_vaja3_podatki.zip**](https://github.com/UrskaGeric/EPG/releases/download/podatki-E3/E3_vaja3_podatki.zip) (100 MB): `eagle.vcf.gz` (92 orlov belorepcev, 218.126 variant, od tega 209.821 dvoalelnih SNP-jev), metapodatki in imena kromosomov.

`git clone` in `git pull` teh podatkov **ne** preneseta. Kako jih uporabite, piše v vaji 3.

### Mape

```text
EPG/
├── index.html           # domača stran knjige
├── E0/ E1/ E2/ E3/      # ena mapa na vajo (slovensko in angleško)
├── literatura/          # članki (PDF, prosto dostopni)
├── images/              # naslovnice knjig na strani Literatura
└── site_libs/, search.json, 404.html   # tehnične datoteke knjige
```

### Branje brez interneta

```bash
git clone https://github.com/UrskaGeric/EPG.git
cd EPG
git pull        # pred vsako vajo
```

Nato odprite `index.html` z dvoklikom. Tega repozitorija ne urejajte. Svoje skripte shranjujte v svoj repozitorij `EPG-2026-priimek` (navodila so v vaji 1).

## English

This repository contains the online book with instructions for the practicals of the course Evolutionary and Population Genetics (EPG).

| Practical | Topic |
|---|---|
| 0 | [Setting up your system: R, RStudio and Quarto](https://urskageric.github.io/EPG/E0/E0_intro_R_EN.html) (homework) |
| 1 | [Version control with Git and GitHub](https://urskageric.github.io/EPG/E1/E1_version_control_EN.html) |
| 2 | [Population genetic models and simulations](https://urskageric.github.io/EPG/E2/E2_simulations_EN.html) |
| 3 | [SNP data, quality control and genotype preparation with PLINK](https://urskageric.github.io/EPG/E3/E3_plink_EN.html) |
| 3 | [Supplement: historical samples (ancient DNA)](https://urskageric.github.io/EPG/E3/E3_ancient_dna_EN.html) |
| 4 | Genetic diversity (coming soon) |
| 5 | Population structure and differentiation in space (coming soon) |
| 6 | Relatedness, inbreeding, ROH and effective size (coming soon) |

### Data (VCF file with SNPs)

The data are too large to be among the repository files. You will find them under [**Releases**](https://github.com/UrskaGeric/EPG/releases) (on the right of the repository page):

- [**E3_practical3_data.zip**](https://github.com/UrskaGeric/EPG/releases/download/podatki-E3/E3_practical3_data.zip) (100 MB): `eagle.vcf.gz` (92 white-tailed eagles, 218,126 variants, of which 209,821 are biallelic SNPs), metadata and chromosome names.

`git clone` and `git pull` do **not** download these data. Practical 3 explains how to use them.

### Reading offline

```bash
git clone https://github.com/UrskaGeric/EPG.git
cd EPG
git pull        # before each practical
```

Then double-click `index.html`. Do not edit this repository. Keep your scripts in your own repository `EPG-2026-surname` (see Practical 1).

## Vir podatkov / Data source

Hansen et al. (2023). Genomic diversity and differentiation between island and mainland populations of white-tailed eagles (*Haliaeetus albicilla*). *Molecular Ecology* 32: 1925–1942. <https://doi.org/10.1111/mec.16858>

Dryad: <https://doi.org/10.5061/dryad.fqz612jt8> (CC0)
