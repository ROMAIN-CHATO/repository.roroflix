# repository.roroflix

Dépôt public de distribution RoroFlix pour Kodi Omega (21). Le développement du skin est séparé. Version de test approuvée : RoroFlix 0.9.1, à vérifier sur Kodi 21.2 (Freebox). La version 0.3.0 est conservée pour retour arrière.

## Installation

Activer GitHub Pages depuis la branche `main`, dossier racine. Après déploiement, télécharger `repository.roroflix-1.0.2.zip` depuis la page de distribution et l’installer dans Kodi via le gestionnaire d’extensions.

## Publication

Seules les versions approuvées sont ajoutées. Les paquets doivent avoir un dossier racine identique à leur identifiant Kodi et un manifeste valide. Placer chaque ZIP dans le dossier de son identifiant ; copier les ressources déclarées ; ajouter le manifeste au catalogue `addons.xml`, puis recalculer `addons-checksum.txt` (MD5 du catalogue, avec fin de ligne) et `addons.xml.md5` pour les installations anciennes. Mettre aussi à jour le ZIP d'installation à la racine et son lien dans `index.html`. Ne pas publier de secrets ni de versions de test non approuvées. Le dépôt d’installation recommandé est 1.0.2, testé sur Freebox. Le catalogue existant conserve provisoirement le manifeste 1.0.1 et le skin 0.9.1 afin de préserver le fonctionnement constaté. Les anciens paquets restent dans leurs dossiers de distribution.

La licence du skin dérivé d’Arctic Horizon 2 reste CC BY-NC-SA 4.0, avec attribution à jurialmunkey ; vérifier les licences des ressources tierces avant distribution. Le paquet distribué contient le skin dérivé, sa licence et les crédits. La licence du code original du dépôt de distribution sera définie séparément.

## Contrôle

Les fichiers sont servis en HTTPS. GitHub Pages ne garantissant pas l’en-tête de hash demandé par Kodi, ce mécanisme facultatif est désactivé ; une empreinte SHA-256 du ZIP est fournie pour vérification manuelle. Le fichier de contrôle texte `addons-checksum.txt` sert à signaler les changements, pas à signer les paquets.
