# Tutoriel : examiner une application Android libre avec F-Droid

F-Droid est un catalogue et un client Android pour découvrir des applications
libres. L’inclusion dans un catalogue ne garantit ni l’absence de défauts, ni
la compatibilité, ni la sécurité d’une application donnée.

**Coût :** le client et les applications citées comme libres sont gratuits;
les services réseau et conditions de chaque projet peuvent varier.  
**Vérification des liens et licence :** 2026-12-18.

## 1. Obtenir le client depuis sa source officielle

1. Ouvrir [f-droid.org](https://f-droid.org/) et utiliser son lien de
   téléchargement officiel.
2. Pour vérifier le fichier, suivre les
   [instructions officielles de vérification APK](https://f-droid.org/en/docs/Verifying_Downloaded_APK/).
   Consulter la clé et son empreinte actuelles sur cette page plutôt que de
   recopier une valeur ancienne depuis ce tutoriel.
3. Android peut demander une autorisation ponctuelle pour installer un
   paquet obtenu hors de la boutique du fabricant. N’accorder cette
   autorisation qu’à la source choisie, suivre l’écran système, puis retirer
   l’autorisation si elle n’est plus nécessaire. Les libellés varient selon
   la version d’Android.
4. Si la signature ou l’empreinte ne correspond pas, annuler l’installation.

## 2. Évaluer une application avant installation

1. Rechercher l’application dans F-Droid et noter son nom ainsi que son
   identifiant de paquet exact.
2. Lire la description, la version, les liens vers le code source et la
   licence indiqués sur sa fiche.
3. Examiner les **Anti-Features** et leur signification. Elles signalent des
   propriétés que certains utilisateurs peuvent vouloir éviter; l’absence
   d’un indicateur ne constitue pas un audit de sécurité.
4. Lire les permissions demandées et vérifier qu’elles sont cohérentes avec
   l’usage attendu. Refuser ou désinstaller si une permission n’est pas
   compréhensible ou nécessaire.
5. Ouvrir la fiche sur le site F-Droid pour comparer la version, les sources
   et, quand elle est affichée, la reproductibilité du build. Ce contrôle ne
   garantit pas l’absence de vulnérabilité.
6. Utiliser la [fiche d’évaluation](docs/fiche-evaluation-application.md)
   pour consigner les vérifications, sans copier de données personnelles.

## 3. Mises à jour et limites

- Utiliser le client F-Droid ou les instructions officielles du développeur
  pour les mises à jour; ne pas récupérer des APK depuis des sites tiers.
- Une application open source peut dépendre de services réseau ou de
  composants non libres. Vérifier ces dépendances séparément.
- Un logiciel libre peut collecter des données ou comporter une faille; lire
  la politique de confidentialité et l’état du projet.
- Le client F-Droid ne rend pas automatiquement toutes les applications
  compatibles avec votre appareil.
- Ne pas publier de sauvegarde d’application, de compte ou de traceur
  contenant des données personnelles.

## Sources officielles

- [Site F-Droid](https://f-droid.org/) — téléchargement du client, consulté le 2026-12-18.
- [Fiche officielle du client](https://f-droid.org/en/packages/org.fdroid.fdroid/) — description, version et licence GPL-3.0-or-later, consultée le 2026-12-18.
- [Vérifier l’APK téléchargé](https://f-droid.org/en/docs/Verifying_Downloaded_APK/) — procédure et clé actuelle, consultée le 2026-12-18.
- [Anti-Features F-Droid](https://f-droid.org/en/docs/Anti-Features/) — indicateurs et limites, consultés le 2026-12-18.
- [FAQ général F-Droid](https://f-droid.org/en/docs/FAQ_-_General/) — avertissement d’exercer son jugement, consulté le 2026-12-18.
