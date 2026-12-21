# SpotBlockAd — Wiki

Bienvenue sur le wiki officiel de **SpotBlockAd**, l'application Android open source en **Rust** qui coupe automatiquement le son des publicités Spotify.

> **By CypherDev** — MIT License — [Code source](https://github.com/CypherDev121/SpotBlockAd) — [Téléchargements](https://github.com/CypherDev121/SpotBlockAd/releases)

## Qu'est-ce que SpotBlockAd ?

SpotBlockAd détecte en temps réel quand Spotify diffuse une publicité (via l'API officielle Spotify) et **met automatiquement le volume en sourdine** pendant la pub, puis **restaure votre volume exact** dès que la musique reprend.

Bonus : une interface type Spotify pour Android — vos playlists, un lecteur plein écran, les contrôles de lecture — le tout dans un design **Modern Glass**.

## Pages du wiki

| Page | Contenu |
|------|---------|
| [[Installation]] | Télécharger et installer l'APK |
| [[Configuration Spotify]] | Créer votre Client ID (obligatoire, 2 min) |
| [[Utilisation]] | Interface, lecture, blocage des pubs |
| [[Sécurité]] | Modèle de sécurité, anti-XSS, PKCE |
| [[Dépannage]] | Problèmes fréquents et solutions |
| [[Compilation]] | Compiler l'APK vous-même |

## Démarrage rapide

1. Téléchargez `SpotBlockAd.apk` depuis [Releases](https://github.com/CypherDev121/SpotBlockAd/releases)
2. Installez-le (autorisez les sources inconnues)
3. Créez votre Client ID sur le [Dashboard Spotify](https://developer.spotify.com/dashboard) — voir [[Configuration Spotify]]
4. Collez le Client ID dans l'app, connectez-vous, c'est parti !
