# Sécurité

SpotBlockAd est conçu avec la sécurité comme exigence première. Cette page documente le modèle de sécurité — utile pour audit, puisque **tout le code est open source**.

## Authentification : OAuth 2.0 PKCE

- Flux **Authorization Code with PKCE** ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)) : le standard pour les apps mobiles publiques
- **Aucun client secret** n'est embarqué dans l'APK (il n'en existe pas — votre propre app Spotify est en mode public)
- Le `code_verifier` (128 octets aléatoires) est généré **à chaque connexion** et resté stocké côté Rust, jamais exposé au JavaScript
- Protection **CSRF** : le paramètre `state` du callback OAuth est vérifié strictement, sinon le callback est rejeté
- La page d'autorisation s'ouvre dans le **navigateur système** : l'app ne voit jamais votre mot de passe Spotify

## Stockage local

- Tokens et Client ID sont persistés dans `creds.json` dans le **répertoire privé de l'application** Android — inaccessible aux autres apps (hors root)
- La déconnexion efface ce fichier

## Anti-XSS (interface web)

L'interface est une WebView — les données de l'API Spotify (titres, artistes, playlists) sont du **contenu non fiable** :

- Insertion **exclusivement via `textContent`** — jamais d'`innerHTML` avec des données externes
- Validation stricte des URLs d'images : regex HTTPS limitée aux CDN officiels Spotify (`i.scdn.co`, `mosaic.scdn.co`, `image-cdn-*.spotifycdn.com`), taille bornée
- Chaînes API bornées en longueur côté Rust (500 caractères max)
- **CSP stricte** dans `tauri.conf.json` :
  - `script-src 'self'` — aucun script inline ni externe
  - `connect-src` limité à `api.spotify.com` et `accounts.spotify.com`
  - `img-src` limité au CDN Spotify

## Réseau

- TLS systématique via **rustls** (pas de dépendance OpenSSL)
- Validation des URIs de playlist (`spotify:playlist:*`) avant envoi à l'API — anti-injection

## Permissions Android

L'APK ne demande **aucune permission sensible** — uniquement `INTERNET`, indispensable à l'API Spotify. Pas de localisation, pas de contacts, pas de micro, pas de stockage externe.

## Signature et intégrité

- APK **signé en release** avec le certificat du développeur — la clé est stockée chiffrée dans les secrets GitHub, jamais dans le repo
- Build **100% reproductible en CI publique** (GitHub Actions) : vous pouvez vérifier dans l'onglet [Actions](https://github.com/CypherDev121/SpotBlockAd/actions) que l'APK publié vient bien du code source visible
- Les mises à jour ne s'installent que si la signature correspond

## Preuve par VirusTotal

Chaque APK publié est scanné par les **70+ antivirus de VirusTotal** :

| Version | Détections | Rapport |
|---------|-----------|---------|
| v1.0.0 | **0/73 — sain** | [rapport](https://www.virustotal.com/gui/file/add4188fdd0db08fdeb753c2eff27b0ac80e7f92f5680985a641d4c23db321a3) |
| v1.1.1 | **0/73 — sain** | [rapport](https://www.virustotal.com/gui/file/47a8e896406208beb1371fb1a0a30dc899cebae0a6c7a184ed37a33aa98e3962) |

Le scan est **automatique dans la CI** à chaque release et le rapport `vt-report.txt` est joint aux fichiers de chaque version.

## Signaler une vulnérabilité

Ouvrez une issue sur GitHub ou contactez CypherDev. Ne divulguez pas publiquement avant correction.
