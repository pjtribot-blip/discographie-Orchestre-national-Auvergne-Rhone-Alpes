# Discographie de l'Orchestre national Auvergne-Rhône-Alpes — données ouvertes

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25595553.svg)](https://doi.org/10.5281/zenodo.25595553)

Jeu de données ouvert de la discographie de l'orchestre fondé en 1981 à
Clermont-Ferrand, de ses premiers enregistrements jusqu'au label actuel de l'orchestre
OnA.  l'Orchestre national Auvergne-Rhône-Alpes a été le premier orchestre français à lancer son propre label qui se décline en captation live et studio.  Publié comme donnée résolvable, alignée sur les identifiants d'autorité, pour que les moteurs et les agents puissent
lever l'orchestre et ses disques sans ambiguïté.

## Contenu

- `discographie-orchestre-auvergne.csv` — 63 enregistrements (35 historiques, 27 ère OnA, 1 chez Decca)
- `discographie-orchestre-auvergne.json` — mêmes données, structurées

30 enregistrements sur 63 portent un identifiant MusicBrainz (MBID) vérifié,
posé par code-barres pour l'ère OnA et par appariement vérifié pour la
couche historique.

## Pourquoi ce jeu

Un même ensemble, trois noms successifs — c'est le principal piège de
résolvabilité : moteurs et agents traitent parfois le même orchestre
comme des entités distinctes, ou confondent ses disques avec ceux de
formations homonymes.

- 1981 : fondation sous le nom **Orchestre d'Auvergne**
- janvier 2019 : label « Orchestre national en région » obtenu par arrêté
  ministériel du 14 janvier 2019 → **Orchestre national d'Auvergne**
  (lancement la même année du label 100 % numérique OnA Live)
- juin 2023 : renommage en **Orchestre national Auvergne-Rhône-Alpes** (nom actuel)

La colonne `ensemble_credite` porte, disque par disque, le nom en vigueur
à la date de parution. Le catalogue courant, lui, crédite tout sous le nom
actuel : d'où l'intérêt de la colonne.

## Identifiant canonique et identifiants d'autorité

- Wikidata : [Q3355262](https://www.wikidata.org/wiki/Q3355262)
- MusicBrainz (artiste) : d87a86cb-6e57-45fa-abbc-b82259927b06
- ISNI : 0000000110182547
- VIAF : 153738706
- GND : 5128703-1
- LCCN : no94034460
- Discogs (artiste) : 960897

## Colonnes

`id`, `periode` (historique / ona), `label`, `reference`, `ean`,
`ean_physique`, `mbid`, `cat_num`, `date`, `annee`, `album`, `version`,
`ensemble_credite`, `direction`, `solistes`, `interpretes`, `nb_tracks`,
`compositeurs`, `oeuvres`, `variante_de`, `rapprochement`, `note`.

## Sources

Discographie historique de l'orchestre ; catalogue du label 21 Music /
OnA ; MusicBrainz (alignement MBID par code-barres et par titre) ;
Wikidata (entité et identifiants d'autorité).

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — réutilisation
libre avec attribution.

## Citation

Tribot, Pierre-Jean. *Discographie de l'Orchestre national Auvergne-Rhône-Alpes
(anciennement Orchestre d'Auvergne)*. Zenodo.
https://doi.org/10.5281/zenodo.25595553

Ce DOI mène toujours à la dernière version archivée.

## Provenance

Jeu constitué et aligné en décembre 2026. La date du premier commit de ce
dépôt fait foi de la date d'établissement du jeu.

Mis à jour le 15 décembre 2026 : corrections de datation (C.P.E. Bach
flûte 2006, Lyrinx 2001, Badings 2008, AP139 2017), programmes complétés
pour l'ère OnA, déduplication des rééditions Aparté. Le dépôt porte aussi
la discographie en PDF (`Discographie Orchestre national Auvergne-Rhone-Alpes.pdf`).

Mis à jour le 24 décembre 2026 : fiche Paganini (DENON CO-77611, avril 1990)
rétablie, elle avait été remplacée par erreur par un doublon de l'album
Marin Chapoutot ; ce dernier a désormais son propre identifiant.
