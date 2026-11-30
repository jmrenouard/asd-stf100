# Enrichir le dictionnaire contrôlé et synchroniser la norme

Consultez le [Dictionnaire STF-100](../03-reference/dictionnaire-stf.md) et les
[Commandes CLI et codes retour](../03-reference/cli-et-codes-retour.md).

## Prérequis

- Installez les dépendances du projet avec `pip install -e ".[pdf,dev]"`.
- Préparez un espace de travail Git dédié depuis `main`.
- Vérifiez la présence des fichiers JSON dans le dossier `spec/`.

## Consignes de sécurité

**ATTENTION :** Synchronisez toujours les fichiers générés après chaque ajout
dans `spec/`.
Des fichiers désynchronisés bloquent la validation continue et faussent la
spécification.

## Étapes

1. Ouvrez `spec/dictionary.json` dans un éditeur de texte.
2. Ajoutez un verbe approuvé dans le tableau `entries` selon ce format :

   ```json
   {
     "word": "PURGER",
     "pos": "v",
     "approved": true,
     "forms": [
       "purgez",
       "purge",
       "purgent",
       "purgé",
       "purgée",
       "purgés",
       "purgées",
       "purgera",
       "purgeront"
     ],
     "meaning": "Évacuer l'air, l'eau ou un fluide d'un circuit.",
     "alternatives": [],
     "stf_example": "Purgez le circuit de freinage avant l'essai.",
     "non_stf_example": ""
   }
   ```

3. Ajoutez un mot non approuvé dans `entries` avec ses remplacements :

   ```json
   {
     "word": "EFFECTUER",
     "pos": "v",
     "approved": false,
     "forms": [
       "effectue",
       "effectuez",
       "effectuent",
       "effectué"
     ],
     "meaning": "Verbe générique qui remplace un verbe d'action précis.",
     "alternatives": [
       "EXÉCUTER",
       "FAIRE",
       "MESURER",
       "VÉRIFIER"
     ],
     "stf_example": "Exécutez le contrôle électrique.",
     "non_stf_example": "Effectuez le contrôle électrique."
   }
   ```

4. Ouvrez `spec/categories.json` pour ajouter une catégorie de noms techniques.
5. Ajoutez un objet complet dans `technical_noun_categories` :

   ```json
   {
     "id": 23,
     "title": "Capteurs et dispositifs de télémétrie",
     "description": "Sondes industrielles, capteurs et modules de télémétrie.",
     "examples": [
       "accéléromètre",
       "anémomètre",
       "capteur de débit",
       "sonde thermique"
     ]
   }
   ```

6. Si vous modifiez une règle, mettez à jour `spec/rules.json`.
7. Générez les fichiers de référence et les fichiers du skill :

   ```bash
   python scripts/sync_docs.py
   ```

8. Compilez le document PDF de la norme dans `dist/` :

   ```bash
   python scripts/build_pdf.py --output dist/ASD-STF100_ISSUE1.pdf
   ```

**NOTE :** Vérifiez les compteurs de catégories dans
`tests/test_spec_integrity.py` si vous ajoutez un identifiant supérieur à 22.

## Vérification

1. Exécutez la suite de tests d'intégrité de la spécification :

   ```bash
   pytest tests/test_spec_integrity.py -v
   ```

2. Vérifiez qu'aucun fichier généré ne diverge de `spec/` :

   ```bash
   python scripts/sync_docs.py --check
   ```

3. Confirmez que les deux commandes retournent le code `0`.

## Retour arrière

1. Si un test échoue, restaurez les fichiers modifiés avec Git :

   ```bash
   git checkout -- spec/ docs/03-reference/ skills/ dist/
   ```

2. Corrigez votre entrée JSON avant une nouvelle synchronisation.

## Documentation associée

- Lexique officiel généré :
  [Dictionnaire STF-100](../03-reference/dictionnaire-stf.md)
- Commandes et options :
  [Commandes CLI et codes retour](../03-reference/cli-et-codes-retour.md)
- Décision d'architecture :
  [ADR-001 Adaptation](../04-explications/adr-001-adaptation-francaise.md)
