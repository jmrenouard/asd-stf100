# Tutoriel : Mode descriptif, dictionnaire et formules LaTeX

> **Objectif pédagogique :** Utiliser le mode `descriptive` de `stf-check`,
> masquer des formules LaTeX et charger un dictionnaire local avec `--dict` ou
> `--no-vocab`.
>
> **Avertissement d'environnement :** Travaillez uniquement dans des fichiers
> temporaires locaux (`/tmp/`).

## Prérequis

Vérifiez que votre poste dispose des éléments suivants :

- Le paquet `asd-stf100` installé (`pip install -e .`)
- Un terminal (`bash` sous Linux/macOS ou `PowerShell` sous Windows)

## Ce que vous allez réaliser

À la fin de ce tutoriel, vous aurez :

1. Validé un texte d'architecture en mode `descriptive` (`<= 25` mots par
   phrase et `<= 6` phrases par paragraphe).
2. Vérifié le masquage des formules LaTeX en ligne (`$...$`) et en bloc
   (`$$...$$`).
3. Testé les options `--no-vocab` et `--dict /tmp/dict_local.md`.

## Étape 1 : Valider une description d'architecture de télémétrie

En mode descriptif, **ASD-STF100** autorise jusqu'à 25 mots par phrase et 6
phrases par paragraphe (Règles 6.3 et 6.6). La norme impose aussi de répéter le
terme exact pour supprimer les pronoms ambigus (Règle 6.2).

Créez `/tmp/telemetry.md` avec un texte d'architecture non conforme :

```markdown
# Architecture de télémétrie

Le collecteur central agrège en continu les métriques des serveurs qui sont surveillés par le plan de contrôle, lequel a été configuré afin de déclencher une alerte quand la latence disque dépasse 15 millisecondes, etc.
```

Lancez `stf-check` avec `--mode descriptive` :

```bash
stf-check --mode descriptive /tmp/telemetry.md
```

Résultat attendu (code retour `1`) :

```text
ERROR   /tmp/telemetry.md:L3 [rule 5.1/6.3] sentence has 34 words (max 25): "Le collecteur central agrège en continu les métriques des..."
ERROR   /tmp/telemetry.md:L3 [rule 3.6] passive voice with agent "sont surveillés par": make the agent the subject.
WARNING /tmp/telemetry.md:L3 [rule 3.7/9.1] verbose phrase "afin de": replace with a direct preposition or approved verb.
WARNING /tmp/telemetry.md:L3 [rule GR-6] Latin abbreviation "etc.": replace with full French words.
WARNING /tmp/telemetry.md:L3 [rule 1.1] unapproved word "agrège": use RASSEMBLER, ADDITIONNER (entry AGRÉGER).
WARNING /tmp/telemetry.md:L3 [rule 1.1] unapproved word "contrôle": use VÉRIFICATION, EXAMEN, COMMANDE (entry CONTRÔLE).
WARNING /tmp/telemetry.md:L3 [rule 1.1] unapproved word "afin": use POUR (entry AFIN).

CHECK   7 words are not in the approved dictionary.
        Each must be an approved technical noun (22 categories) or technical verb (4 categories):
        collecteur, central, métriques, lequel, latence, millisecondes, etc

Result: 2 errors, 5 warnings.
```

Remplacez `/tmp/telemetry.md` par une version descriptive claire. Observez la
répétition volontaire de `module de surveillance` et le comptage de `15 ms` et
`10 secondes` comme un seul mot chacun (Règle 8.6.2) :

```markdown
# Architecture de télémétrie

Le collecteur reçoit les mesures de chaque serveur du cluster.
Le module de surveillance lit ces mesures toutes les 10 secondes.
Si la latence disque dépasse 15 ms, le module de surveillance envoie une alerte.
Ainsi, l'équipe détecte le ralentissement avant la panne.
```

Relancez le linter en mode descriptif :

```bash
stf-check --mode descriptive /tmp/telemetry.md
```

Résultat attendu (code retour `0`) :

```text
CHECK   5 words are not in the approved dictionary.
        Each must be an approved technical noun (22 categories) or technical verb (4 categories):
        collecteur, cluster, latence, ainsi, ralentissement

Result: 0 errors, 0 warnings.
The text obeys the ASD-STF100 structural rules verified by this linter.
Manual review remains required to verify approved word meanings.
```

## Étape 2 : Rédiger une note technique avec formules LaTeX

Le linter masque automatiquement les expressions `$...$` et les blocs `$$...$$`
placés en colonne 0 avant de compter les mots. Les symboles mathématiques ne
déclenchent donc aucune fausse alerte lexicale.

Créez `/tmp/note_math.md` avec des formules en ligne et en bloc :

```markdown
# Calcul de latence moyenne

Le module de surveillance calcule la latence moyenne sur une fenêtre de $N$ mesures.
La formule suivante définit la valeur moyenne $\bar{L}$ à partir de chaque valeur $L_i$ :

$$
\bar{L} = \frac{1}{N} \sum_{i=1}^{N} L_i
$$

Si la valeur $\bar{L}$ dépasse le seuil critique $k^*$, le système envoie une alerte.
```

Validez `/tmp/note_math.md` en mode descriptif :

```bash
stf-check --mode descriptive /tmp/note_math.md
```

Résultat attendu (code retour `0`) :

```text
CHECK   3 words are not in the approved dictionary.
        Each must be an approved technical noun (22 categories) or technical verb (4 categories):
        moyenne, latence, formule

Result: 0 errors, 0 warnings.
The text obeys the ASD-STF100 structural rules verified by this linter.
Manual review remains required to verify approved word meanings.
```

## Étape 3 : Tester `--no-vocab` et un dictionnaire local `--dict`

Créez un fichier `/tmp/note_domaine.md` contenant des termes propres à votre
domaine :

```markdown
# Note de télémétrie

Chaque sonde mesure la latence du service toutes les 10 secondes.
La télémétrie reste active pendant la maintenance.
```

Exécutez d'abord le linter avec `--no-vocab` pour ignorer la vérification
lexicale tout en conservant les règles de structure et de grammaire :

```bash
stf-check --mode descriptive --no-vocab /tmp/note_domaine.md
```

Résultat attendu :

```text
Result: 0 errors, 0 warnings.
The text obeys the ASD-STF100 structural rules verified by this linter.
Manual review remains required to verify approved word meanings.
```

Créez maintenant un dictionnaire local `/tmp/dict_local.md` respectant le
format tabulaire reconnu par `stf-check` sous le titre `## Entrées approuvées` :

```markdown
# Dictionnaire local

## Entrées approuvées

| Mot | Cat. | Formes fléchies | Sens approuvé | Exemple STF |
| :--- | :--- | :--- | :--- | :--- |
| `TÉLÉMÉTRIE` | n | télémétries | Collecte automatisée des mesures système. | Le service active la télémétrie locale. |
| `LATENCE` | n | latences | Délai mesuré entre une requête et sa réponse. | La latence reste sous 15 ms. |
| `SONDE` | n | sondes | Capteur logiciel qui mesure un indicateur technique. | Chaque sonde envoie ses mesures. |
```

Exécutez `stf-check` avec `--dict /tmp/dict_local.md` :

```bash
stf-check --mode descriptive --dict /tmp/dict_local.md /tmp/note_domaine.md
```

Résultat attendu :

```text
CHECK   9 words are not in the approved dictionary.
        Each must be an approved technical noun (22 categories) or technical verb (4 categories):
        chaque, mesure, service, toutes, les, secondes, reste, active, maintenance

Result: 0 errors, 0 warnings.
The text obeys the ASD-STF100 structural rules verified by this linter.
Manual review remains required to verify approved word meanings.
```

L'option `--dict` remplace le dictionnaire par défaut par votre fichier local.
Les mots `sonde`, `latence` et `télémétrie` sont maintenant reconnus comme
approuvés et disparaissent de la liste `CHECK`.

## Étape 4 : Nettoyer les fichiers de test

Supprimez les quatre fichiers temporaires :

```bash
rm -f /tmp/telemetry.md /tmp/note_math.md /tmp/note_domaine.md /tmp/dict_local.md
```

## Prochaines étapes

- Appliquer les règles dans des procédures :
  [Guides pratiques](../02-guides-pratiques/index.md)
- Consulter les options CLI et le dictionnaire complet :
  [Référence](../03-reference/index.md)
- Comprendre les principes de la norme :
  [Explications](../04-explications/index.md)
