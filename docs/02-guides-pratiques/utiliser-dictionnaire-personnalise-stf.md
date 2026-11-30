# Utiliser un dictionnaire métier personnalisé avec stf-check

Consultez les
[Commandes CLI et codes retour](../03-reference/cli-et-codes-retour.md) et les
[Catégories techniques](../03-reference/categories-techniques.md).

## Prérequis

- Installez le paquet `asd-stf100` dans votre environnement Python.
- Identifiez les termes approuvés et interdits de votre domaine métier.
- Préparez un fichier documentaire Markdown à analyser.

## Consignes de sécurité

**ATTENTION :** Gardez les règles de sécurité et de structure avant d'étendre
le lexique.
Un dictionnaire incomplet masque des termes ambigus dans les procédures
critiques.

## Étapes

### Option A : créer un dictionnaire Markdown

1. Créez un fichier `dictionnaire-metier.md` avec les tableaux suivants :

   ```markdown
   # Dictionnaire métier personnalisé

   ## Mots en -ant approuvés (Règle 3.5)

   | Mot | Catégorie |
   |---|---|
   | `isolant` | mot en `-ant` approuvé |

   ## Entrées approuvées

   | Mot | Cat. | Formes fléchies | Sens approuvé | Exemple STF |
   |---|---|---|---|---|
   | `PURGER` | v | purgez, purge, purgent, purgé | Évacuer l'air ou un fluide d'un circuit. | Purgez le circuit hydraulique. |
   | `TURBINE` | n | turbines | Machine tournante entraînée par un fluide. | Arrêtez la turbine avant l'ouverture. |

   ## Entrées non approuvées et remplacements

   | Mot non approuvé | Cat. | Formes | Remplacements STF | Exemple non-STF | Exemple STF |
   |---|---|---|---|---|---|
   | `STOPPER` | v | stoppe, stoppez, stoppent, stoppé | ARRÊTER, COUPER | Stoppez la pompe. | Arrêtez la pompe. |
   ```

2. Analysez une procédure avec ce dictionnaire Markdown :

   ```bash
   stf-check --mode procedural --dict dictionnaire-metier.md docs/02-guides-pratiques/ma-procedure.md
   ```

### Option B : créer un dictionnaire JSON

1. Créez un fichier `dictionnaire-metier.json` conforme au schéma officiel :

   ```json
   {
     "meta": {
       "approved_ant": [
         "pendant",
         "suivant",
         "courant",
         "composant"
       ]
     },
     "entries": [
       {
         "word": "CALIBRER",
         "pos": "v",
         "approved": true,
         "forms": [
           "calibrez",
           "calibre",
           "calibrent",
           "calibré"
         ],
         "meaning": "Régler un capteur par rapport à une valeur étalon.",
         "alternatives": [],
         "stf_example": "Calibrez la sonde avant la mesure.",
         "non_stf_example": ""
       },
       {
         "word": "STOPPER",
         "pos": "v",
         "approved": false,
         "forms": [
           "stoppe",
           "stoppez",
           "stoppent",
           "stoppé"
         ],
         "meaning": "Anglicisme qui double ARRÊTER ou COUPER.",
         "alternatives": [
           "ARRÊTER",
           "COUPER"
         ],
         "stf_example": "Arrêtez le moteur.",
         "non_stf_example": "Stoppez le moteur."
       }
     ]
   }
   ```

2. Analysez un document descriptif avec ce dictionnaire JSON :

   ```bash
   stf-check --mode descriptive --dict dictionnaire-metier.json docs/04-explications/architecture.md
   ```

### Option C : mener un audit progressif

1. Lancez une analyse structurelle sans dictionnaire avec `--no-vocab` :

   ```bash
   stf-check --mode procedural --no-vocab docs/02-guides-pratiques/ma-procedure.md
   ```

2. Corrigez les erreurs de longueur, de voix passive et de ponctuation.
3. Lancez ensuite la validation complète avec votre dictionnaire métier :

   ```bash
   stf-check --mode procedural --dict dictionnaire-metier.json docs/02-guides-pratiques/ma-procedure.md
   ```

4. Ajoutez chaque terme technique valide absent dans votre dictionnaire métier.

## Vérification

1. Vérifiez le chargement du dictionnaire personnalisé en Python :

   ```bash
   python -c "from asd_stf100.stf_check import load_dictionary; d = load_dictionary('dictionnaire-metier.json'); print(len(d.approved), len(d.unapproved))"
   ```

2. Confirmez que `stf-check` affiche zéro erreur et zéro avertissement.

## Retour arrière

1. Si un dictionnaire personnalisé bloque vos analyses, lancez la vérification
   avec le dictionnaire officiel par défaut :

   ```bash
   stf-check --mode procedural docs/02-guides-pratiques/ma-procedure.md
   ```

2. Corrigez les entrées fautives de votre fichier JSON ou Markdown avant toute
   nouvelle exécution.

## Documentation associée

- Options et codes retour :
  [Commandes CLI et codes retour](../03-reference/cli-et-codes-retour.md)
- Catégories autorisées :
  [Catégories techniques](../03-reference/categories-techniques.md)
- Principes de la norme :
  [Principes ASD-STF100](../04-explications/principes-asd-stf100.md)
