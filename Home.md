# SpotBlockAd — Wiki

Bienvenue sur le guide officiel de **SpotBlockAd**, l'application Android open source en **Rust** qui coupe automatiquement le son des publicités Spotify.

> **By CypherDev** — MIT — [💻 Code source](https://github.com/CypherDev121/SpotBlockAd) — [📥 Télécharger l'APK](https://github.com/CypherDev121/SpotBlockAd/releases/latest) — 🛡️ VirusTotal **0/73 sain**

## Qu'est-ce que SpotBlockAd ?

SpotBlockAd détecte en temps réel quand Spotify diffuse une publicité (via l'API officielle Spotify) et **met automatiquement le volume en sourdine** pendant la pub, puis **restaure votre volume exact** dès que la musique reprend.

Bonus : une interface type Spotify pour Android — vos playlists, un lecteur plein écran, les contrôles de lecture — le tout dans un design **Modern Glass** animé.

## 🚀 Démarrage rapide (5 minutes)

```
1. Téléchargez et installez l'APK      → [[Installation]]
2. Créez votre Client ID Spotify       → [[Configuration Spotify]]  ⚠️ OBLIGATOIRE
3. Collez-le dans l'app et connectez-vous
4. C'est parti — les pubs sont muettes !
```

## 📖 Pages du wiki

| Page | Contenu |
|------|---------|
| [[Installation]] | Télécharger et installer l'APK pas à pas |
| [[Configuration Spotify]] | Créer votre Client ID (obligatoire, 2 min, gratuit) |
| [[Utilisation]] | Interface, lecture, blocage des pubs |
| [[Sécurité]] | PKCE, anti-XSS, preuves VirusTotal 0/73 |
| [[Dépannage]] | Problèmes fréquents et solutions |
| [[Compilation]] | Compiler l'APK vous-même |

## ❓ Questions fréquentes

**Ça marche avec Spotify Free ?**
Oui — la détection et le blocage des pubs fonctionnent en compte gratuit. Seul le contrôle de lecture à distance (boutons play/skip) nécessite Premium, c'est une limitation imposée par Spotify.

**Pourquoi créer un Client ID ?**
C'est gratuit et ça prend 2 minutes. Spotify exige une "app" par utilisateur de l'API — c'est aussi ce qui garantit votre sécurité : personne d'autre n'accède à vos données. Voir [[Configuration Spotify]].

**L'app est-elle sûre ?**
Code 100% open source, build public en CI, APK signé release, **0/73 antivirus sur VirusTotal**, aucune permission sensible. Détails : [[Sécurité]].

**Un problème ?**
Consultez le [[Dépannage]] — ou ouvrez une [issue](https://github.com/CypherDev121/SpotBlockAd/issues).
