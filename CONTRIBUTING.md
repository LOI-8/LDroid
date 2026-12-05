# Contribuer à LDroid

## Soumettre une application

1. Forkez le repo puis créez une branche.
2. Ajoutez `metadata/<applicationId>.yml` en vous basant sur `metadata/com.mobos.launcher.yml`.
3. Fournissez l’APK (dans `repo/`) ou un lien de release stable dans la fiche.
4. Ouvrez une Pull Request.

## Checklist de revue (mainteneurs)

- [ ] Source publique accessible + licence claire.
- [ ] L’APK correspond au source/version annoncé (versionCode cohérent).
- [ ] Signature vérifiée (et stable dans le temps).
- [ ] Permissions raisonnables pour la fonction de l’app.
- [ ] Scan anti-malware / analyse statique (MobSF ou équivalent) sans alerte critique.
- [ ] Pas de trackers non déclarés / pas de comportement trompeur.
- [ ] Installation et lancement testés.

Aucune app n’est publiée sans validation d’un mainteneur.
