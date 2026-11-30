# Corriger les erreurs fréquentes ASD-STF100

Consultez les [Règles de rédaction](../03-reference/regles-redaction.md) et
le [Dictionnaire STF-100](../03-reference/dictionnaire-stf.md) avant de
corriger un fichier.

## Prérequis

- Installez le paquet `asd-stf100` dans votre environnement Python.
- Sauvegardez le document cible avant toute modification.
- Identifiez les erreurs avec `stf-check` en mode procédural.

## Consignes de sécurité

**ATTENTION :** Copiez le fichier source avant de corriger le texte.
Une édition directe supprime la trace des formulations initiales.

## Étapes

1. Lancez le linter sur votre fichier pour lister les écarts :

   ```bash
   python -m asd_stf100.stf_check --mode procedural <fichier.md>
   ```

2. Appliquez les huit corrections ci-dessous selon chaque code de règle signalé.

### Exemple 1 : Phrase longue (Règle 5.1)

Limitez chaque phrase procédurale à 20 mots ou moins.

Avant (non conforme) :

```markdown
Vérifiez tous les journaux système du serveur principal puis sauvegardez la base de données complète avant de redémarrer les services réseau secondaires de production.
```

Après (conforme) :

```markdown
1. Vérifiez les journaux système du serveur principal.
2. Sauvegardez la base de données complète.
3. Redémarrez les services réseau secondaires.
```

### Exemple 2 : Modaux interdits (Règle 3.2)

Remplacez `devrait`, `pourrait` et `éventuellement` par l'impératif direct ou
une condition claire.

Avant (non conforme) :

```markdown
L'opérateur devrait arrêter le service web qui pourrait éventuellement bloquer la mise à jour.
```

Après (conforme) :

```markdown
1. Arrêtez le service web avant la mise à jour.
2. Si le service web reste actif, forcez son arrêt.
```

### Exemple 3 : Point-virgule (Règle 8.1)

Supprimez le point-virgule et divisez la phrase en deux instructions.

Avant (non conforme) :

```markdown
Ouvrez le fichier de configuration ; modifiez ensuite la valeur du délai réseau.
```

Après (conforme) :

```markdown
1. Ouvrez le fichier de configuration.
2. Modifiez la valeur du délai réseau.
```

### Exemple 4 : Voix passive avec `par` (Règle 3.6)

Nommez le sujet actif en début de phrase à la place du passif.

Avant (non conforme) :

```markdown
Le serveur de secours est démarré par l'administrateur après chaque coupure électrique.
```

Après (conforme) :

```markdown
L'administrateur démarre le serveur de secours après chaque coupure électrique.
```

### Exemple 5 : Gérondif en `-ant` (Règle 3.5)

Remplacez le gérondif par deux étapes séquentielles à l'impératif.

Avant (non conforme) :

```markdown
En exécutant ce script de maintenance sur le nœud actif, vous supprimez tous les fichiers temporaires présents dans le dossier système local.
```

Après (conforme) :

```markdown
1. Exécutez ce script de maintenance sur le nœud actif.
2. Supprimez les fichiers temporaires du dossier système local.
```

### Exemple 6 : Locutions lourdes (Règle 3.7)

Remplacez `il faut`, `procéder à` et `afin de` par un verbe d'action direct.

Avant (non conforme) :

```markdown
Il faut procéder à la sauvegarde du dossier principal afin de conserver une copie complète des fichiers critiques sur le disque externe.
```

Après (conforme) :

```markdown
Sauvegardez le dossier principal sur le disque externe pour garder une copie des fichiers critiques.
```

### Exemple 7 : Abréviations latines (GR-6)

Remplacez `etc.` et `cf.` par des noms français complets et un verbe clair.

Avant (non conforme) :

```markdown
Vérifiez les journaux système, les disques locaux, les cartes réseau, etc., cf. la documentation de référence écrite pour cette version logicielle.
```

Après (conforme) :

```markdown
1. Vérifiez les journaux système, les disques locaux et les cartes réseau.
2. Consultez la documentation de référence de cette version.
```

### Exemple 8 : Termes non approuvés (Règle 1.1)

Remplacez les termes non approuvés comme `effectuer` et les tournures
indirectes comme `permettre` par une action directe.

Avant (non conforme) :

```markdown
Effectuez une vérification du service principal pour permettre au serveur secondaire de recevoir tout le trafic réseau pendant la phase de coupure.
```

Après (conforme) :

```markdown
1. Vérifiez l'état du service principal.
2. Basculez le trafic réseau vers le serveur secondaire.
```

## Vérification

1. Exécutez de nouveau `stf-check` en mode procédural après vos corrections :

   ```bash
   python -m asd_stf100.stf_check --mode procedural <fichier.md>
   ```

2. Vérifiez que la sortie affiche `Result: 0 errors, 0 warnings.`.
3. Si une erreur persiste, corrigez la ligne signalée puis lancez le test.

## Retour arrière

1. Si la réécriture change le sens technique, restaurez le fichier initial :

   ```bash
   cp <fichier>.bak <fichier.md>
   ```

2. Exécutez de nouveau `stf-check` après la restauration du fichier.

## Documentation associée

- Catalogue des 53 règles :
  [Règles de rédaction](../03-reference/regles-redaction.md)
- Lexique officiel :
  [Dictionnaire STF-100](../03-reference/dictionnaire-stf.md)
- Fondements de la norme :
  [Principes ASD-STF100](../04-explications/principes-asd-stf100.md)
