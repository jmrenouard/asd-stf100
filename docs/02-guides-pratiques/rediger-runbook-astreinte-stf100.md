# Rédiger un runbook d'astreinte en ASD-STF100

Consultez la
[Matrice Diátaxis (FR)](../03-reference/matrice-diataxis-fr.md) avant de créer
un nouveau runbook opérationnel.

## Prérequis

- Identifiez le symptôme exact et l'alerte associée dans `03-reference/`.
- Disposez des commandes réelles d'état, d'action, de vérification et de
  secours.
- Vérifiez que le runbook cible le répertoire `docs/02-guides-pratiques/`.

## Consignes de sécurité

**ATTENTION :** Testez chaque commande sur un environnement isolé avant la mise
en astreinte.
Une commande fausse aggrave l'incident en production.

## Étapes

1. Placez un lien vers la référence des seuils dès l'en-tête du runbook.
2. Listez les accès, droits et sauvegardes dans `## Prérequis`.
3. Ajoutez une consigne `AVERTISSEMENT` ou `ATTENTION` dans
   `## Consignes de sécurité`.
4. Rédigez chaque action dans `## Étapes` à l'impératif actif en 20 mots ou
   moins.
5. Ajoutez une commande de vérification exacte dans `## Vérification`.
6. Décrivez une procédure de secours complète dans `## Retour arrière`.
7. Reliez le pied de page vers `03-reference/` et `04-explications/`.
8. Utilisez les trois modèles complets ci-dessous selon votre type d'incident.

### Exemple 1 : Bascule primaire PostgreSQL avec Patroni

````markdown
# Runbook : Bascule primaire PostgreSQL avec Patroni

Consultez les [Seuils de réplication](../03-reference/seuils-patroni.md)
avant de lancer la bascule.

## Prérequis

- Disposez d'un accès SSH vers le nœud de gestion PostgreSQL.
- Vérifiez qu'un nœud secondaire reste sain et synchronisé.
- Vérifiez que le retard de réplication reste inférieur à 10 Mo.

## Consignes de sécurité

**ATTENTION :** Coupez le trafic d'écriture applicatif avant la bascule manuelle.
Des écritures actives pendant le changement de rôle endommagent les données.

## Étapes

1. Ouvrez une session SSH sur le nœud de gestion.
2. Affichez l'état actuel du cluster Patroni :

   ```bash
   patronictl -c /etc/patroni/patroni.yml list
   ```

3. Notez le nom du nœud `Leader` actif et du nœud `Replica` cible.
4. Bloquez les écritures sur le répartiteur applicatif.
5. Exécutez la bascule vers le nœud secondaire sain :

   ```bash
   patronictl -c /etc/patroni/patroni.yml switchover --leader pg-01 --candidate pg-02 --force
   ```

6. Attendez 15 secondes la fin de l'élection du nouveau nœud primaire.
7. Ouvrez le trafic d'écriture sur le répartiteur applicatif.

## Vérification

1. Vérifiez la topologie Patroni mise à jour :

   ```bash
   patronictl -c /etc/patroni/patroni.yml list
   ```

2. Vérifiez que `pg-02` affiche le rôle `Leader` et l'état `running`.
3. Examinez les journaux PostgreSQL pendant 60 secondes sans nouvelle erreur.

## Retour arrière

1. Si `pg-02` refuse les connexions, coupez le trafic applicatif.
2. Basculez le rôle primaire vers l'ancien nœud sain :

   ```bash
   patronictl -c /etc/patroni/patroni.yml switchover --leader pg-02 --candidate pg-01 --force
   ```

3. Vérifiez que `pg-01` reprend l'état `running` puis rétablissez le trafic.

## Documentation associée

- Référence des seuils : [Seuils Patroni](../03-reference/seuils-patroni.md)
- Topologie cluster : [Architecture HA](../04-explications/topologie-ha.md)
````

### Exemple 2 : Renouvellement d'urgence d'un certificat TLS expiré

````markdown
# Runbook : Renouvellement d'urgence d'un certificat TLS expiré

Consultez la [Matrice des certificats](../03-reference/certificats-tls.md)
avant de renouveler le certificat.

## Prérequis

- Disposez des droits `sudo` sur le serveur mandataire frontal.
- Vérifiez la date d'expiration du certificat actif sur le port 443.
- Préparez le répertoire de sauvegarde `/var/backups/tls/`.

## Consignes de sécurité

**ATTENTION :** Sauvegardez le certificat et la clé privée avant le
renouvellement.
Une perte de clé bloque le redémarrage du serveur frontal.

## Étapes

1. Sauvegardez le dossier `/etc/letsencrypt/` actuel :

   ```bash
   sudo tar -czf /var/backups/tls/letsencrypt-bak.tar.gz /etc/letsencrypt/
   ```

2. Forcez le renouvellement du certificat cible :

   ```bash
   sudo certbot renew --cert-name api.exemple.fr --force-renewal
   ```

3. Testez la syntaxe du serveur frontal Nginx :

   ```bash
   sudo nginx -t
   ```

4. Rechargez la configuration Nginx sans coupure de service :

   ```bash
   sudo systemctl reload nginx
   ```

## Vérification

1. Interrogez le certificat servi sur le port 443 :

   ```bash
   echo | openssl s_client -connect api.exemple.fr:443 2>/dev/null | openssl x509 -noout -dates
   ```

2. Vérifiez que le champ `notAfter` affiche la nouvelle date valide.
3. Vérifiez que les requêtes HTTPS retournent le code HTTP `200`.

## Retour arrière

1. Si Nginx refuse de charger le certificat, restaurez l'archive :

   ```bash
   sudo tar -xzf /var/backups/tls/letsencrypt-bak.tar.gz -C /
   ```

2. Testez la configuration puis rechargez le service Nginx :

   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```

3. Vérifiez que le service répond de nouveau sur le port 443.

## Documentation associée

- Inventaire TLS : [Matrice des certificats](../03-reference/certificats-tls.md)
- Flux TLS : [Chaîne de confiance](../04-explications/chaine-confiance.md)
````

### Exemple 3 : Purge sécurisée d'un disque saturé en production

````markdown
# Runbook : Purge sécurisée d'un disque saturé en production

Consultez les [Seuils de stockage](../03-reference/seuils-disque.md) avant de
supprimer des fichiers.

## Prérequis

- Disposez d'un accès `sudo` sur l'hôte concerné.
- Identifiez le point de montage saturé au-delà de 90 %.
- Vérifiez la disponibilité d'un espace d'archive distant.

## Consignes de sécurité

**ATTENTION :** Ne supprimez jamais un fichier ouvert sans vider son descripteur.
Une suppression brute maintient l'espace bloqué et fausse l'état du service.

## Étapes

1. Affichez l'occupation des systèmes de fichiers locaux :

   ```bash
   df -h
   ```

2. Listez les dix plus gros fichiers dans `/var/log/` :

   ```bash
   sudo find /var/log -type f -printf '%s %p\n' | sort -nr | head -n 10
   ```

3. Copiez les journaux anciens vers le stockage d'archive distant :

   ```bash
   sudo rsync -az /var/log/app/*.gz backup@archives.interne:/logs/app/
   ```

4. Supprimez les archives de plus de 7 jours déjà copiées :

   ```bash
   sudo find /var/log/app -type f -name '*.gz' -mtime +7 -delete
   ```

5. Réduisez les journaux système `systemd` à 500 Mo :

   ```bash
   sudo journalctl --vacuum-size=500M
   ```

## Vérification

1. Vérifiez de nouveau l'espace libre sur la partition cible :

   ```bash
   df -h /var/log
   ```

2. Vérifiez que l'occupation descend sous le seuil de 80 %.
3. Vérifiez l'absence de processus bloqués avec `sudo lsof +L1`.

## Retour arrière

1. Si un audit exige un ancien journal, récupérez le fichier archivé :

   ```bash
   sudo rsync -az backup@archives.interne:/logs/app/<fichier>.gz /var/log/app/
   ```

2. Vérifiez que le service applicatif écrit de nouveau dans `/var/log/`.

## Documentation associée

- Seuils d'alerte : [Seuils de stockage](../03-reference/seuils-disque.md)
- Politique de rétention : [Cycle des journaux](../04-explications/retention-journaux.md)
````

## Vérification

1. Exécutez `stf-check` sur le runbook rédigé :

   ```bash
   python -m asd_stf100.stf_check --mode procedural docs/02-guides-pratiques/<runbook>.md
   ```

2. Vérifiez l'ensemble du maillage Diátaxis en mode strict :

   ```bash
   python -m asd_stf100.diataxis_check_fr docs --strict --check-stf
   ```

3. Confirmez zéro erreur et zéro avertissement sur les deux commandes.

## Retour arrière

1. Si le runbook bloque la validation CI, restaurez la révision précédente :

   ```bash
   git checkout -- docs/02-guides-pratiques/<runbook>.md
   ```

2. Corrigez les phrases signalées puis lancez les deux validateurs.

## Documentation associée

- Règles de structure :
  [Matrice Diátaxis (FR)](../03-reference/matrice-diataxis-fr.md)
- Méthode complète :
  [Guide Diátaxis](../04-explications/methodologie-diataxis-et-docs-as-code.md)
