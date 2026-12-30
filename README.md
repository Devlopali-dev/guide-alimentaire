# Mon assiette

Application web mobile de suivi alimentaire quotidien et hebdomadaire. Elle fonctionne comme une application installable (PWA), sans compte, sans serveur et sans dépendance externe.

![Version](https://img.shields.io/badge/version-1.1.1-2f6b45)
![Licence](https://img.shields.io/badge/licence-GPL%20v3-blue)
![Stack](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-lightgrey)

**Démo en ligne : <https://devlopali-dev.github.io/guide-alimentaire/>**

## Présentation

Mon assiette aide à suivre un plan alimentaire au fil de la journée et de la semaine. L'interface est pensée d'abord pour le téléphone : grandes zones tactiles, navigation par onglets et saisie en quelques gestes.

## Fonctionnalités

| Onglet | Contenu |
| --- | --- |
| **Jour** | Repas du jour à cocher (petit-déjeuner, déjeuner, dîner) : légumes à sélection multiple, crudités, protéines, féculents et dessert. |
| **Semaine** | Compteurs hebdomadaires comparés aux objectifs de fréquence. |
| **Courses** | Liste de courses à cocher. |
| **Repères** | Règles et recommandations à consulter, numéro de version de l'application. |

Autres caractéristiques :

- Installation sur l'écran d'accueil (manifeste web et icônes dédiées).
- Utilisation hors connexion grâce à un service worker (réseau d'abord, cache en secours).
- Données conservées localement dans le navigateur (`localStorage`), sans aucune transmission.

## Confidentialité

- Aucune donnée n'est envoyée à un serveur ni à un service tiers : tout reste sur l'appareil utilisé.
- Il n'y a pas de synchronisation entre appareils. Vider les données du navigateur efface le suivi.
- Le dépôt est public et ne contient aucune donnée personnelle ni document source.

## Avertissement

Cette application est un outil d'organisation personnelle. Elle ne remplace ni un avis médical ni un suivi par un professionnel de santé.

## Installation sur téléphone

1. Ouvrir la [démo en ligne](https://devlopali-dev.github.io/guide-alimentaire/) dans le navigateur du téléphone.
2. **iPhone (Safari)** : Partager, puis « Sur l'écran d'accueil ».
   **Android (Chrome)** : menu, puis « Ajouter à l'écran d'accueil » ou « Installer l'application ».

## Exécution en local

Aucune étape de build. Servir le dossier avec n'importe quel serveur statique, par exemple :

```bash
python3 -m http.server 8080
```

Puis ouvrir <http://localhost:8080>. Le service worker nécessite `localhost` ou HTTPS.

## Structure du dépôt

```
.
├── index.html                Application (interface, styles et logique)
├── sw.js                     Service worker (mode hors connexion)
├── manifest.webmanifest      Manifeste PWA
├── icon-180.png / -192 / -512  Icônes de l'application
├── CHANGELOG.md              Journal des versions
└── LICENSE
```

## Déploiement

Le site est publié avec GitHub Pages depuis la branche `main`, à la racine :
**Settings > Pages > Deploy from a branch > `main` / `(root)`**.

## Gestion des versions

Le projet suit le [versionnage sémantique](https://semver.org/lang/fr/) `MAJEUR.MINEUR.CORRECTIF` : correction en `1.1.1`, ajout de fonctionnalité en `1.2.0`.

À chaque version, mettre à jour ensemble :

1. la constante `VERSION` dans `index.html` ;
2. le nom du cache dans `sw.js` ;
3. `CHANGELOG.md` ;
4. le tag Git `vX.Y.Z` et la release GitHub correspondante.

Le détail des évolutions est dans le [journal des versions](CHANGELOG.md).

## Licence

Distribué sous licence GNU GPL v3. Voir le fichier [LICENSE](LICENSE).
