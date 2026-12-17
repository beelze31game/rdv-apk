# Grand Line Mobile
Décompresser à la racine du dépôt rdv-apk, branche main. Settings > Pages > Source : GitHub Actions. Lancer Actions > Compiler RDV APK et publier Pages > Run workflow si nécessaire. Le fichier rdv.apk sera disponible sur Pages et dans les artifacts du workflow.

## Confidentialité
Le dépôt et l'APK contiennent les sept rendez-vous en clair. Le mot de passe JavaScript ne protège que l'affichage. Ne publier que si tu acceptes cette exposition. Aucun identifiant Teams. Les modifications restent sur l'appareil (localStorage), sans synchronisation. Désinstaller efface normalement les modifications.

## Signature stable (fortement recommandée avant le premier build)
Créer localement : `keytool -genkeypair -keystore rdv.jks -alias rdv -keyalg RSA -keysize 2048 -validity 10000` (même mot de passe pour clé et magasin). Encoder le fichier en base64, puis créer les secrets Actions RDV_KEYSTORE_B64 et RDV_STORE_PASSWORD. Ne jamais committer le fichier jks. Conserver une copie privée. Sans ces secrets, chaque compilation génère une nouvelle signature : les mises à jour nécessiteront une désinstallation et risquent de perdre les données. Le premier APK doit idéalement être signé avec la clé stable.

Compilation non exécutée ici. Le workflow utilise Gradle 8.9, AGP 8.7.3, JDK 17 et SDK 35. targetSdk 34 ; distribution directe, pas Play Store. 
