# LDroid — Repo F-Droid communautaire

LDroid est un dépôt F-Droid ouvert : chacun peut proposer son application Android, avec une **revue manuelle** avant publication pour éviter les malwares et protéger les utilisateurs.

## Ajouter le dépôt dans F-Droid

1. Ouvrir **F-Droid** sur Android.
2. Aller dans **Paramètres → Dépôts → +**.
3. Ajouter l’URL du dépôt :
   - `https://loi-8.github.io/LDroid/repo` *(à confirmer selon l’hébergement choisi)*
4. Scanner le QR code / ajouter la clé de signature du dépôt (publiée dans les Releases de ce repo).

> Tant que le dépôt n’est pas publié, vous pouvez installer les APK directement depuis les [Releases GitHub](https://github.com/LOI-8/LDroid/releases).

## Proposer une application

Les soumissions se font par **Pull Request**.

### Prérequis
- L’application doit être **légale**, ne pas contenir de malware/spyware, et respecter la vie privée des utilisateurs.
- Le code source doit être public (lien vers le dépôt).
- Fournir une licence claire.
- L’APK doit être signé (signature de release stable, pas une clé debug jetable si possible).
- Pas de traqueurs/publicités trompeuses non signalées.

### Comment soumettre
1. Forkez ce dépôt.
2. Créez un fichier `metadata/<id.application>.yml` (voir `metadata/com.mobos.launcher.yml` pour l’exemple).
3. Ajoutez l’APK dans `repo/` **ou** indiquez l’URL de la release GitHub dans la fiche metadata.
4. Ouvrez une Pull Request en utilisant le modèle fourni.

### Revue (obligatoire avant publication)
Chaque soumission est revue avant fusion/publication :
- vérification de la source et de la licence ;
- analyse de l’APK (permissions, comportement suspect, trackers connus) ;
- contrôle de cohérence (id, versionCode, signature) ;
- test d’installation de base.

Une app peut être refusée ou retirée en cas de risque de sécurité, de fraude ou de non-respect de ces règles.

## Structure

```
config.yml.example   Exemple de configuration fdroidserver (sans secrets)
metadata/            Fiches des applications (une par app)
repo/                APK publiés et index généré
archive/             Anciennes versions
```

## Publier / mettre à jour l’index (mainteneurs)

```bash
cp config.yml.example config.yml   # puis renseigner les valeurs locales
fdroid update --create-metadata
fdroid deploy
```

`config.yml`, les keystores et fichiers de signature ne doivent **jamais** être commités.
