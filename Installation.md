# Installation

## Prérequis

- Un appareil **Android 7.0 (API 24) ou supérieur** — couvre tous les appareils Android actuels
- L'**application Spotify officielle** installée et connectée à votre compte
- Une connexion internet

> L'APK est **universel** : il fonctionne sur les architectures arm64, armv7, x86 et x86_64 (téléphones, tablettes, émulateurs).

## Étapes

### 1. Télécharger l'APK

Rendez-vous sur la page [Releases](https://github.com/CypherDev121/SpotBlockAd/releases) et téléchargez **`SpotBlockAd.apk`** de la dernière version.

### 2. Autoriser l'installation

Android bloque par défaut les APK hors Play Store :

- **Android 8+** : lors de l'ouverture de l'APK, Android propose *Paramètres → Autoriser les applications de cette source* (Chrome, fichiers, etc.)
- **Android 7** : *Paramètres → Sécurité → Sources inconnues*

### 3. Installer

Ouvrez le fichier `SpotBlockAd.apk` téléchargé et appuyez sur **Installer**.

> **Note Play Protect** : SpotBlockAd est signé avec le certificat release du développeur (CypherDev) et son code est entièrement open source et compilé en CI publique. Si Play Protect affiche un avertissement générique "application inconnue", c'est normal pour toute app hors Play Store — vérifiez la signature et le code source si vous le souhaitez.

### 4. Premier lancement

L'app affiche la page de connexion. Avant de pouvoir lier votre compte Spotify, vous devez créer votre Client ID : voir [[Configuration Spotify]].

## Mise à jour

Pour mettre à jour vers une nouvelle version : téléchargez le nouvel APK et installez-le **par-dessus** l'ancien — vos réglages (Client ID, connexion) sont conservés car la signature est identique.

> Si Android refuse l'installation en disant que le certificat diffère, c'est que l'APK ne vient pas de la release officielle.
