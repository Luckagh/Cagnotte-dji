# Cagnotte v1.0.0
Décompresser à la racine du dépôt Cagnotte, puis activer GitHub Pages sur main / root.
Créer une release avec le tag v1.0.0 et joindre le ZIP.
Pour chaque mise à jour, modifier VERSION dans app.js, le numéro affiché dans index.html, CACHE dans sw.js et version.json. Déployer tous les fichiers ensemble, puis vérifier GitHub Pages avant de publier la release. Le fichier version.json déployé déclenche le blocage, pas le tag GitHub seul.
Le stockage local est indépendant de Cagnotte-dji. Exporter régulièrement une sauvegarde JSON. Ne pas effacer les données du site.
La détection nécessite Internet. Une fois détectée, la version requise est mémorisée localement. Une mise à jour peut nécessiter plusieurs tentatives si le déploiement ou le cache est en retard. Tester sur iPhone avant publication.
