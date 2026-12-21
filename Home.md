# SpotBlockAd — Wiki officiel

> ⚠️ **Projet en cours de développement (BETA)** — des bugs peuvent survenir. Signalez-les dans les [Issues](https://github.com/CypherDev121/SpotBlockAd/issues) : chaque retour fait avancer le projet.

Bienvenue sur le wiki de **SpotBlockAd**, l'application Android open source qui met automatiquement en sourdine les publicités Spotify.

## Démarrage rapide

1. **[Installez l'APK](Installation)** depuis les [Releases](https://github.com/CypherDev121/SpotBlockAd/releases)
2. **[Créez votre Client ID Spotify](Configuration-Spotify)** (gratuit, 2 minutes)
3. **[Connectez votre compte](Utilisation)** et laissez la protection faire le reste

## Sommaire

| Page | Contenu |
| :--- | :--- |
| [[Installation]] | Téléchargement, installation, mise à jour propre (sans doublon) |
| [[Configuration Spotify]] | Création du Client ID pas à pas |
| [[Utilisation]] | Interface 4 onglets, recherche, lecteur, blocage |
| [[Architecture]] | Couches techniques, tokens de thème, pipeline CI |
| [[Securite]] | VirusTotal 0/73, anti-XSS, OAuth PKCE |
| [[Depannage]] | Solutions aux problèmes courants |
| [[Compilation]] | Build local et CI |

## Questions fréquentes

**Ça marche avec Spotify gratuit ?**
Oui — les pubs existent surtout sur les comptes Free, c'est précisément la cible.

**Pourquoi un Client ID personnel ?**
Spotify l'exige pour toute app tierce. C'est gratuit, sans limite pour un usage personnel, et ça garantit que personne d'autre ne contrôle votre connexion.

**L'application est-elle sûre ?**
Chaque release est scannée par **73 antivirus (VirusTotal : 0 détection)**, le code est 100% open source et le build est public et reproductible — voir [[Securite]].

**Une nouvelle version crée une deuxième icône ?**
Non — corrigé en v1.3.0 (`singleTask` + retrait de la catégorie TV). Si vous voyez encore deux icônes d'anciennes versions, désinstallez tout puis réinstallez la dernière release.
