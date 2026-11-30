# Tutoriel : Construire un portail MkDocs Material Diátaxis en local

> **Objectif pédagogique :** Générer un portail `logiciel` avec
> `diataxis-fr-scaffold`, rédiger quatre pages Diátaxis, valider avec
> `diataxis-fr-check --strict --check-stf` puis compiler avec `mkdocs build`.
>
> **Avertissement d'environnement :** Travaillez uniquement dans le dossier
> temporaire `~/demo-portail`.

## Prérequis

Vérifiez que votre environnement local dispose des éléments suivants :

- Le paquet `asd-stf100` installé (`pip install -e .`)
- `mkdocs` et `mkdocs-material` installés
  (`pip install -r requirements-docs.txt`)
- Un dossier cible inexistant ou vide (`~/demo-portail`)

## Ce que vous allez réaliser

À la fin de ce tutoriel, vous aurez :

1. Généré l'arborescence Diátaxis FR (`--profile logiciel --with-ci`).
2. Créé une page exemple dans chacun des quatre quadrants.
3. Validé le contenu avec `diataxis-fr-check --strict --check-stf`.
4. Compilé le site statique avec `mkdocs build --strict`.

## Étape 1 : Générer l'arborescence `logiciel` avec la chaîne CI

Exécutez `diataxis-fr-scaffold` avec le profil `logiciel` et l'option
`--with-ci` :

```bash
diataxis-fr-scaffold ~/demo-portail --profile logiciel --with-ci
```

Résultat attendu :

```text
[CREATE DIR] .../demo-portail/docs
[CREATE DIR] .../demo-portail/docs/assets
[CREATE DIR] .../demo-portail/docs/assets/architecture
[CREATE DIR] .../demo-portail/docs/assets/runbooks
[CREATE DIR] .../demo-portail/docs/01-tutoriels
[CREATE DIR] .../demo-portail/docs/02-guides-pratiques
[CREATE DIR] .../demo-portail/docs/03-reference
[CREATE DIR] .../demo-portail/docs/04-explications
[CREATE DIR] .../demo-portail/.github
[CREATE DIR] .../demo-portail/.github/workflows
[CREATE DIR] .../demo-portail/.vale
[CREATE DIR] .../demo-portail/.vale/styles
[CREATE DIR] .../demo-portail/.vale/styles/STF100
[WRITE] .../demo-portail/docs/index.md
[WRITE] .../demo-portail/docs/01-tutoriels/index.md
[WRITE] .../demo-portail/docs/02-guides-pratiques/index.md
[WRITE] .../demo-portail/docs/03-reference/index.md
[WRITE] .../demo-portail/docs/04-explications/index.md
[WRITE] .../demo-portail/mkdocs.yml
[WRITE] .../demo-portail/.vale.ini
[WRITE] .../demo-portail/.markdownlint.json
[WRITE] .../demo-portail/.github/workflows/docs-ci.yml
[WRITE] .../demo-portail/.vale/styles/STF100/ModauxInterdits.yml
[WRITE] .../demo-portail/.vale/styles/STF100/LocutionsLourdes.yml
[WRITE] .../demo-portail/.vale/styles/STF100/PointVirgule.yml
[WRITE] .../demo-portail/.vale/styles/STF100/AbreviationsLatines.yml
```

## Étape 2 : Créer une page dans chacun des quatre quadrants

Créez quatre pages reliées entre elles par des liens relatifs.

### 1. Tutoriel (`01-tutoriels/01-premier-pas.md`)

````markdown
# Tutoriel : Premier pas avec le service

> **Objectif pédagogique :** Démarrer le service local dans un dossier de test.

## Prérequis

- Python `3.10` ou supérieur

## Étape 1 : Lancer le service

Exécutez la commande suivante :

```bash
python -m http.server 8000
```

## Prochaines étapes

- Consulter les procédures : [Guides pratiques](../02-guides-pratiques/index.md)
- Lire les paramètres : [Référence](../03-reference/index.md)
- Comprendre les flux : [Explications](../04-explications/index.md)
````

### 2. Guide pratique (`02-guides-pratiques/redemarrer-service.md`)

Ce runbook suit le mode procédural **ASD-STF100** sans avertissement :

```markdown
# Redémarrer le service applicatif

Consultez la [Référence des paramètres](../03-reference/parametres-service.md) avant l'intervention.

## Prérequis

- Disposez d'un accès administrateur sur le serveur cible.

## Consignes de sécurité

**ATTENTION :** Arrêtez le trafic applicatif avant le redémarrage. Une coupure directe ferme les sessions actives.

## Étapes

1. Ouvrez un terminal sur le serveur cible.
2. Exécutez la commande `systemctl restart mon-service`.

## Vérification

1. Vérifiez que l'état affiché indique `active (running)`.

## Retour arrière

1. Si le service échoue, exécutez `systemctl start mon-service.bak`.

## Documentation associée

- Paramètres du service : [Référence](../03-reference/parametres-service.md)
- Vue des flux : [Architecture des flux](../04-explications/architecture-flux.md)
```

### 3. Référence (`03-reference/parametres-service.md`)

```markdown
# Référence : Paramètres du service

Spécification des paramètres de configuration du service applicatif.

| Paramètre | Type | Valeur par défaut | Unité |
| :--- | :--- | :--- | :--- |
| `PORT_ECOUTE` | entier | `8080` | port TCP |
| `DELAI_ARRET` | entier | `15` | secondes |
| `NIVEAU_JOURNAL` | chaîne | `INFO` | sans unité |

## Documents associés

- Appliquer la procédure : [Redémarrer le service](../02-guides-pratiques/redemarrer-service.md)
- Comprendre l'architecture : [Architecture des flux](../04-explications/architecture-flux.md)
```

### 4. Explication avec diagramme Mermaid (`04-explications/architecture-flux.md`)

Placez un bloc `mermaid` de premier niveau dans la page d'explication :

````markdown
# Architecture des flux du service

Ce document présente le routage des requêtes entrantes vers le service applicatif.

```mermaid
sequenceDiagram
    Client->>Proxy: Requête HTTP
    Proxy->>Service: Appel interne
    Service->>Proxy: Réponse 200
```

Le proxy inverse absorbe les pics de charge avant de transmettre les appels.
Ce découplage isole les pannes temporaires du serveur applicatif.

## Références associées

- Paramètres du service : [Référence](../03-reference/parametres-service.md)
- Procédure de redémarrage : [Guides pratiques](../02-guides-pratiques/redemarrer-service.md)
````

Vous pouvez aussi employer un graphe de flux `flowchart LR` au premier niveau :

```mermaid
flowchart LR
    Client["Client"] --> Proxy["Proxy inverse"]
    Proxy --> Service["Service applicatif"]
```

## Étape 3 : Valider la documentation et compiler le site MkDocs

Lancez d'abord le validateur Diátaxis FR en mode strict avec contrôle STF :

```bash
diataxis-fr-check ~/demo-portail/docs --strict --check-stf
```

Résultat attendu (code retour `0`) :

```text
CHECK   12 words are not in the approved dictionary.
        Each must be an approved technical noun (22 categories) or technical verb (4 categories):
        référence, cible, flux, intervention, administrateur, trafic, applicatif, redémarrage, sessions, terminal
        échoue, architecture

Result: 0 errors, 0 warnings.
The text obeys the ASD-STF100 structural rules verified by this linter.
Manual review remains required to verify approved word meanings.
Summary: 0 error(s), 0 warning(s) across 9 markdown file(s).
```

Placez-vous ensuite dans `~/demo-portail` et compilez le site en mode strict :

```bash
cd ~/demo-portail
mkdocs build --strict
```

Résultat attendu :

```text
INFO    -  Cleaning site directory
INFO    -  Building documentation to directory: .../demo-portail/site
INFO    -  Documentation built in 0.72 seconds
```

Pour prévisualiser le site dans votre navigateur local, exécutez `mkdocs serve`.

## Étape 4 : Nettoyer le portail de démonstration

Supprimez le dossier temporaire après vos essais :

```bash
rm -rf ~/demo-portail
```

## Prochaines étapes

- Publier en production :
  [Guides pratiques](../02-guides-pratiques/index.md)
- Vérifier les options de `build_versioned_docs.py` :
  [Référence](../03-reference/index.md)
- Comprendre l'architecture de publication :
  [Explications](../04-explications/index.md)
