# Evolucijska in populacijska genetika: vaje / Evolutionary and Population Genetics: practicals

**Spletna knjiga z navodili / Online book: <https://urskageric.github.io/EPG/>**

[Slovenščina](#slovenščina) · [English](#english)

## Slovenščina

V tem repozitoriju je spletna knjiga z navodili za vaje pri predmetu Evolucijska in populacijska genetika (EPG).

| Vaja | Tema | Opomba |
|---|---|---|
| 0 | [Vzpostavitev sistema: R, RStudio in Quarto](https://urskageric.github.io/EPG/E0/E0_uvod_R.html) | (domače delo) |
| 0 | [Orodja za bioinformatike: Linux, WSL in Docker](https://urskageric.github.io/EPG/E0/E0_orodja.html) | (neobvezno) |
| 1 | [Nadzor različic z Gitom in GitHubom](https://urskageric.github.io/EPG/E1/E1_nadzor_razlicic.html) | |
| 2 | [Modeli in simulacije v populacijski genetiki](https://urskageric.github.io/EPG/E2/E2_simulacije.html) | |
| 3 | [SNP-podatki, kontrola kakovosti in priprava genotipov s PLINK-om](https://urskageric.github.io/EPG/E3/E3_plink.html) | |
| 3 | [Dodatek: posebnosti muzejskih vzorcev (stara DNA)](https://urskageric.github.io/EPG/E3/E3_stara_dna.html) | |
| 4 | [Genetska raznolikost](https://urskageric.github.io/EPG/E4/E4_raznolikost.html) | |
| 5 | [Populacijska struktura in diferenciacija v prostoru](https://urskageric.github.io/EPG/E5/E5_struktura.html) | [podatki](https://github.com/UrskaGeric/EPG/releases/tag/podatki-E5) |
| 5 | [Dodatek: matematično ozadje metod za strukturo populacij](https://urskageric.github.io/EPG/E5/E5_matematika.html) | |
| 6 | Sorodnost, inbriding, ROH in efektivna velikost | (kmalu) |

### Podatki (datoteka VCF s SNP-ji)

Podatki so preveliki, da bi bili med datotekami repozitorija. Najdete jih pod [**Releases**](https://github.com/UrskaGeric/EPG/releases) (desno na strani repozitorija):

- [**E3_plink_podatki.zip**](https://github.com/UrskaGeric/EPG/releases/download/podatki-E3/E3_plink_podatki.zip) (100 MB): `eagle.vcf.gz` (92 orlov belorepcev, 218.126 variant, od tega 209.821 dvoalelnih SNP-jev), metapodatki in imena kromosomov.

Prenesete jih v **brskalniku**: kliknite na ime datoteke zgoraj in ZIP se shrani v mapo Prenosi (*Downloads*). Računa GitHub ne potrebujete. `git clone` in `git pull` teh podatkov **ne** preneseta. Kako jih uporabite, piše v vaji 3.

### Mape

```text
EPG/
├── README.md            # ta stran
├── index.html           # domača stran knjige (odprite to datoteko)
├── uvod_SL.html         # uvod v slovenščini
├── uvod_EN.html         # uvod v angleščini
├── literatura.html      # priporočena literatura
├── E0/                  # vaja 0: R, RStudio, Quarto; Linux, WSL, Docker
├── E1/                  # vaja 1: Git in GitHub
├── E2/                  # vaja 2: modeli in simulacije
├── E3/                  # vaja 3: PLINK in kontrola kakovosti; stara DNA
├── E4/                  # vaja 4: genetska raznolikost
├── E5/                  # vaja 5: populacijska struktura; dodatek (matematično ozadje)
├── literatura/          # članki (PDF, prosto dostopni)
├── images/              # naslovnice knjig na strani Literatura
├── site_libs/           # tehnične datoteke knjige (meni, videz)
├── search.json          # iskalnik po knjigi
├── .nojekyll            # nastavitev za GitHub Pages
└── 404.html             # preusmeri stare naslove strani na nove
```

V vsaki mapi vaje so slovenska in angleška stran (`.html`) ter slike.

### Branje brez interneta

```bash
git clone https://github.com/UrskaGeric/EPG.git
cd EPG
git pull        # pred vsako vajo
```

Nato odprite `index.html` z dvoklikom. Tega repozitorija ne urejajte. Svoje skripte shranjujte v svoj repozitorij `EPG-2026-priimek` (navodila so v vaji 1).

## English

This repository contains the online book with instructions for the practicals of the course Evolutionary and Population Genetics (EPG).

| Practical | Topic | Note |
|---|---|---|
| 0 | [Setting up your system: R, RStudio and Quarto](https://urskageric.github.io/EPG/E0/E0_intro_R_EN.html) | (homework) |
| 1 | [Version control with Git and GitHub](https://urskageric.github.io/EPG/E1/E1_version_control_EN.html) | |
| 2 | [Population genetic models and simulations](https://urskageric.github.io/EPG/E2/E2_simulations_EN.html) | |
| 3 | [SNP data, quality control and genotype preparation with PLINK](https://urskageric.github.io/EPG/E3/E3_plink_EN.html) | |
| 3 | [Supplement: historical samples (ancient DNA)](https://urskageric.github.io/EPG/E3/E3_ancient_dna_EN.html) | |
| 4 | Genetic diversity | (coming soon) |
| 5 | Population structure and differentiation in space | (coming soon) |
| 6 | Relatedness, inbreeding, ROH and effective size | (coming soon) |

### Data (VCF file with SNPs)

The data are too large to be among the repository files. You will find them under [**Releases**](https://github.com/UrskaGeric/EPG/releases) (on the right of the repository page):

- [**E3_plink_data.zip**](https://github.com/UrskaGeric/EPG/releases/download/podatki-E3/E3_plink_data.zip) (100 MB): `eagle.vcf.gz` (92 white-tailed eagles, 218,126 variants, of which 209,821 are biallelic SNPs), metadata and chromosome names.

Download them in your **browser**: click the file name above and the ZIP is saved to your Downloads folder. You do not need a GitHub account. `git clone` and `git pull` do **not** download these data. Practical 3 explains how to use them.

### Folders

```text
EPG/
├── README.md            # this page
├── index.html           # home page of the book (open this file)
├── uvod_SL.html         # introduction in Slovenian
├── uvod_EN.html         # introduction in English
├── literatura.html      # recommended reading
├── E0/                  # Practical 0: R, RStudio, Quarto; Linux, WSL, Docker (in Slovenian)
├── E1/                  # Practical 1: Git and GitHub
├── E2/                  # Practical 2: models and simulations
├── E3/                  # Practical 3: PLINK and quality control; ancient DNA
├── literatura/          # papers (PDF, open access)
├── images/              # book covers on the Literature page
├── site_libs/           # technical files of the book (menu, style)
├── search.json          # search index of the book
├── .nojekyll            # setting for GitHub Pages
└── 404.html             # redirects old page addresses to the new ones
```

Each practical folder contains the Slovenian and English pages (`.html`) and figures.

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
