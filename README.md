# OntoMIM — Ontologie des Médicaments et des Interactions Médicamenteuses

Ontologie OWL 2 / SWRL pour la détection des conflits de prescription : interactions médicamenteuses,
contre-indications, allergies et doublons de principe actif.

Projet du Master 2 SII (module Ontologies et Web sémantique), MESSADENE Amayes et ZEROUR Sofiane, 2026.
**Démonstration académique : ne pas utiliser pour une décision clinique.**

## Identifiant et documentation

| | |
|---|---|
| IRI de l'ontologie | `https://w3id.org/ontomim` (termes en `#`, par exemple `https://w3id.org/ontomim#PrincipeActif`) |
| Version | 1.1 (`https://w3id.org/ontomim/1.1`) |
| Documentation | <https://sofiane-eng.github.io/ontoMIM/> |
| Licence | [CC BY 4.0](LICENSE) |

L'IRI renvoie la documentation à un navigateur, et l'ontologie (Turtle, RDF/XML, JSON-LD ou N-Triples) à un
logiciel, selon l'en-tête `Accept`.

La version 1.1 change l'identifiant (IRI permanente w3id.org au lieu de l'IRI par défaut de Protégé), ajoute les
métadonnées de publication (licence, auteurs, sources), les libellés des relations inverses et les liens vers ChEBI
et DINTO. Les axiomes logiques (classes, propriétés, individus, restrictions et règles SWRL) sont ceux de la
version 1.0 rendue le 1er décembre 2026, et les requêtes donnent les mêmes résultats.
Le journal des tests (`protege/tests/`) porte sur la version 1.0.

## Interopérabilité

Chaque principe actif est relié (`skos:exactMatch`) à :

- **Wikidata** (32 liens) : la requête fédérée `protege/requetes/federee/QC12b_service.rq` compare les codes ATC
  d'OntoMIM à ceux de Wikidata (35 codes sur 35 identiques) ;
- **ChEBI** et **DINTO**, l'ontologie des interactions médicamenteuses (Herrero-Zazo et al., 2015). DINTO reprend les
  classes de ChEBI pour les substances : 29 principes actifs y sont reliés par leur identifiant ChEBI, l'amiodarone et
  le fluconazole par l'identifiant propre de DINTO, et le lithium par un lien approché (`skos:closeMatch`) vers le
  carbonate de lithium, le sel contenu dans Téralithe. Requête : `protege/requetes/QC12c.rq`.

Les identifiants ChEBI viennent de Wikidata et ont été vérifiés un par un dans ChEBI et dans DINTO 1.2. Deux ont été
corrigés : tramadol (Wikidata donne l'énantiomère (R,R)) et citalopram (identifiant absent de DINTO).

## Lancer le point d'accès SPARQL avec Docker

```bash
git clone https://github.com/sofiane-eng/ontoMIM.git
cd ontoMIM
docker compose up -d --build
```

Point d'accès : `http://localhost:3030/ontomim/sparql` (interface : <http://localhost:3030>).
Il sert l'ontologie et les faits déduits par le raisonneur HermiT (`protege/ontomim-inferences.ttl`).

```sparql
PREFIX : <https://w3id.org/ontomim#>
SELECT ?prescription ?interaction WHERE { ?prescription :presenteInteraction ?interaction }
```

## Contenu

| Chemin | |
|---|---|
| `protege/ontomim.owl`, `protege/ontomim.ttl` | l'ontologie (RDF/XML, Turtle) |
| `protege/ontomim-inferences.ttl` | l'ontologie et les 652 faits déduits par HermiT, servis par le point d'accès |
| `protege/requetes/` | les requêtes SPARQL des questions de compétence et leurs résultats (QC12c : liens vers ChEBI et DINTO, ajoutée en 1.1) |
| `docs/` | la documentation (WIDOCO), servie par GitHub Pages |
| `donnees/` | les données sources (classeurs Excel) |
| `sources/` | le thésaurus des interactions médicamenteuses de l'ANSM (septembre 2023) et son index |
