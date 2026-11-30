# Tutoriel : Réécrire un runbook d'incident en ASD-STF100

> **Objectif pédagogique :** Transformer un runbook d'incident complexe en
> procédure **ASD-STF100** conforme, puis valider le résultat avec
> `stf-check`.
>
> **Avertissement d'environnement :** Travaillez uniquement dans un fichier
> temporaire local (`/tmp/runbook_incident.md`).

## Prérequis

Vérifiez que votre environnement local dispose des éléments suivants :

- Le paquet `asd-stf100` installé (`pip install -e .`)
- Un terminal (`bash` sous Linux/macOS ou `PowerShell` sous Windows)

## Ce que vous allez réaliser

À la fin de ce tutoriel, vous aurez :

1. Corrigé quatre cas d'incidents fréquents selon **ASD-STF100**.
2. Analysé un runbook complet non conforme avec `stf-check`.
3. Réécrit ce runbook avec `**ATTENTION :**`, vérifications et retour arrière.

## Étape 1 : Appliquer la norme sur quatre scénarios d'incident

Étudiez ces quatre transformations avant de réécrire le runbook complet.

### Scénario 1 : Bascule d'un cluster de base de données

**Avant (non conforme) :**

> Avant de procéder au basculement manuel du cluster primaire, il conviendrait
> de vérifier que le nœud secondaire est bien synchronisé et qu'aucune écriture
> n'est éventuellement active ; sinon une corruption pourrait survenir lors de
> l'opération effectuée par l'administrateur.

**Après (conforme) :**

> **ATTENTION :** Coupez le trafic applicatif avant la bascule. Les écritures
> actives peuvent endommager la base de données.
>
> 1. Vérifiez que le nœud secondaire est synchronisé.
> 2. Si des écritures sont actives, coupez le trafic sur le nœud primaire.
> 3. Activez le nœud secondaire comme nouveau primaire.

Corrections appliquées :

- Ajout d'une consigne `ATTENTION` avec commande puis risque matériel.
- Suppression de `procéder à`, `il conviendrait`, `éventuellement` et
  `pourrait`.
- Suppression du point-virgule et de la voix passive avec `par`.
- Placement de la condition avant la virgule (Règle 5.4).

### Scénario 2 : Consigne matérielle (`AVERTISSEMENT` vs `ATTENTION`)

**Avant (non conforme) :**

> Il faut faire attention lors de l'intervention sur le boîtier d'alimentation
> du rack, car des bornes sous tension pourraient blesser le technicien ou
> détériorer les commutateurs voisins.

**Après (conforme) :**

> **AVERTISSEMENT :** Coupez l'alimentation du boîtier avant d'ouvrir le capot.
> Les bornes sous tension causent des blessures graves ou la mort.

Corrections appliquées :

- Choix de `AVERTISSEMENT` car un risque corporel existe (Règle 7.1).
- Démarrage par l'ordre de mise en sécurité suivi du risque exact (Règles 7.2
  et 7.3).

### Scénario 3 : Liste verticale d'interdictions lors d'un déploiement

**Avant (non conforme) :**

> Assurez-vous que les opérateurs ne contournent pas l'authentification,
> stockent des mots de passe en clair ou désactivent le journal d'audit pendant
> un déploiement.

**Après (conforme) :**

> Pendant le déploiement en production :
>
> - Ne contournez pas l'authentification.
> - Ne stockez pas de mots de passe en clair.
> - Ne désactivez pas le journal d'audit.

Corrections appliquées :

- Découpage en liste verticale introduite par deux-points (`:`).
- Répétition de la négation complète dans chaque élément (Règle 4.3).

### Scénario 4 : Nettoyage des journaux sans gérondif ni passif

**Avant (non conforme) :**

> En exécutant ce script, les fichiers temporaires seront automatiquement
> supprimés par le service de nettoyage et les anciens journaux devraient
> disparaître.

**Après (conforme) :**

> 1. Exécutez ce script.
> 2. Le service de nettoyage supprime les fichiers temporaires.
> 3. Le service supprime ensuite les anciens journaux.

Corrections appliquées :

- Suppression du gérondif `En exécutant` (Règle 3.5).
- Suppression du passif avec `par` et du modal `devraient` (Règles 3.6 et 3.2).

## Étape 2 : Analyser un runbook complet non conforme

Créez le fichier temporaire `/tmp/runbook_incident.md` avec ce runbook complet
qui cumule plusieurs écarts :

```markdown
# Runbook : Bascule d'urgence du cluster

Avant de procéder au basculement du cluster, il conviendrait de vérifier que le nœud secondaire est prêt et qu'aucune écriture n'est éventuellement active ; sinon une corruption pourrait survenir lorsque la base est arrêtée par l'administrateur.

En exécutant le script de bascule, les anciens journaux seront archivés par le service et vous devez effectuer un contrôle rapide.
```

Lancez le linter en mode procédural :

```bash
python -m asd_stf100.stf_check --mode procedural /tmp/runbook_incident.md
```

Résultat attendu (code retour `1`) :

```text
ERROR   /tmp/runbook_incident.md:L3 [rule 5.1/6.3] sentence has 35 words (max 20): "Avant de procéder au basculement du cluster, il conviendr..."
ERROR   /tmp/runbook_incident.md:L3 [rule 8.1] semicolon found: "Avant de procéder au basculement du cluster, il conviendr...". Split into two sentences.
ERROR   /tmp/runbook_incident.md:L3 [rule 3.2] forbidden conditional or uncertainty word "éventuellement": use direct mood or explicit condition.
ERROR   /tmp/runbook_incident.md:L3 [rule 3.2] forbidden conditional or uncertainty word "pourrait": use direct mood or explicit condition.
ERROR   /tmp/runbook_incident.md:L3 [rule 3.6] passive voice with agent "est arrêtée par": make the agent the subject.
ERROR   /tmp/runbook_incident.md:L5 [rule 5.1] sentence has 21 words (max 20): "En exécutant le script de bascule, les anciens journaux s..."
ERROR   /tmp/runbook_incident.md:L5 [rule 3.6] passive voice with agent "seront archivés par": make the agent the subject.
WARNING /tmp/runbook_incident.md:L3 [rule 1.1] unapproved word "procéder": use EXÉCUTER, FAIRE, PASSER À (entry PROCÉDER).
WARNING /tmp/runbook_incident.md:L3 [rule 1.1] unapproved word "éventuellement": use SI NÉCESSAIRE, SUPPRIMER (entry ÉVENTUELLEMENT).
WARNING /tmp/runbook_incident.md:L3 [rule 1.1] unapproved word "pourrait": use POUVOIR (PRÉSENT) (entry POURRAIT).
WARNING /tmp/runbook_incident.md:L5 [rule 5.3] redundant procedural modal "vous devez": use direct imperative mood.
WARNING /tmp/runbook_incident.md:L5 [rule 3.5] gerund "En exécutant": replace with "pendant que" or two imperative actions.
WARNING /tmp/runbook_incident.md:L5 [rule 3.7/9.1] verbose phrase "effectuer un": replace with a direct preposition or approved verb.
WARNING /tmp/runbook_incident.md:L5 [rule 1.1] unapproved word "effectuer": use FAIRE, EXÉCUTER (entry EFFECTUER).
WARNING /tmp/runbook_incident.md:L5 [rule 1.1] unapproved word "contrôle": use VÉRIFICATION, EXAMEN, COMMANDE (entry CONTRÔLE).

CHECK   12 words are not in the approved dictionary.
        Each must be an approved technical noun (22 categories) or technical verb (4 categories):
        basculement, cluster, conviendrait, nœud, prêt, écriture, sinon, corruption, survenir, administrateur
        exécutant, script

Result: 7 errors, 8 warnings.
```

## Étape 3 : Réécrire le runbook et valider à zéro erreur

Remplacez `/tmp/runbook_incident.md` par la version corrigée, dotée des sections
`## Prérequis`, `## Étapes`, `## Vérification` et `## Retour arrière` :

```markdown
# Basculer le cluster primaire

**ATTENTION :** Coupez le trafic applicatif avant la bascule. Les écritures actives peuvent endommager les données du cluster.

## Prérequis

- Disposez d'un accès administrateur sur les deux serveurs du cluster.
- Vérifiez que le nœud secondaire fonctionne en mode normal.

## Étapes

1. Arrêtez le serveur applicatif sur le nœud primaire.
2. Vérifiez que le nœud secondaire est synchronisé.
3. Si une écriture reste active, coupez la connexion réseau entrante.
4. Démarrez la bascule sur le nœud secondaire.
5. Exécutez le script de nettoyage sur les anciens journaux.

## Vérification

1. Vérifiez que le nœud secondaire traite les nouvelles requêtes.
2. Vérifiez que l'état du cluster indique un mode normal.

## Retour arrière

1. Si la bascule échoue, arrêtez le service sur le nœud secondaire.
2. Redémarrez le serveur primaire initial puis rétablissez le trafic.
```

Relancez la vérification en mode procédural :

```bash
python -m asd_stf100.stf_check --mode procedural /tmp/runbook_incident.md
```

Résultat attendu (code retour `0`) :

```text
CHECK   13 words are not in the approved dictionary.
        Each must be an approved technical noun (22 categories) or technical verb (4 categories):
        nœud, cluster, trafic, applicatif, primaire, écritures, administrateur, synchronisé, écriture, entrante
        script, requêtes, échoue

Result: 0 errors, 0 warnings.
The text obeys the ASD-STF100 structural rules verified by this linter.
Manual review remains required to verify approved word meanings.
```

La section `CHECK` liste uniquement les noms techniques ou termes de domaine à
confirmer manuellement dans le contexte du projet.

## Étape 4 : Nettoyer le fichier temporaire

Supprimez le fichier temporaire après validation :

```bash
rm -f /tmp/runbook_incident.md
```

## Prochaines étapes

- Consulter les guides prêts à l'emploi :
  [Guides pratiques](../02-guides-pratiques/index.md)
- Vérifier toutes les règles et entrées lexicales :
  [Référence](../03-reference/index.md)
- Approfondir la méthode :
  [Explications](../04-explications/index.md)
