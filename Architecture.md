# Architecture — SpotBlockAd

## Vue d'ensemble multi-couches

| Couche | Responsabilités | Points d'intégration |
| :--- | :--- | :--- |
| **HTML / CSS / JS** | **Toute l'interface** — écrans, navigation 4 onglets, mini-lecteur, cartes. Tauri 2 utilise une WebView Android native. | Événement `player-state` + commandes `invoke()` vers Rust |
| **Rust (core / moteur)** | OAuth 2.0 PKCE, polling API Spotify (3 s), détection des pubs, compteurs persistés, sérialisation d'état | FFI interne Tauri ; contrats stables documentés dans `AGENT.md` |
| **Kotlin** | **Uniquement** `VolumePlugin.kt` — contrôle du volume multimédia Android (mute/restauration). Aucun écran natif. | Appelé depuis Rust pendant les pubs |
| **Python** | Outillage CI hors-runtime : `tools/virustotal-scan.py` (scan 73 antivirus), `tools/patch-manifest.py` (anti-doublon) | Exécutés dans GitHub Actions, jamais dans l'APK |

> **Important** : il n'existe pas d'écrans Kotlin/Compose dans ce projet. Toute modification d'interface se fait dans `src/` (WebView).

## Navigation & écrans (v1.3.0)

- **Accueil** : carte héros `Blocage des pubs` (interrupteur, compteurs, waveform, pastilles `Protection en temps réel` / `Filtres à jour`), chips `Statistiques` / `Filtres` / `Historique` / `Mode Éco` / `Règles`.
- **Bloqueur** : grille de statistiques, Mode Éco, historique de blocage de la session.
- **Playlists** : recherche Spotify (titres/playlists/albums, lecture directe), grille de playlists, carte d'erreur avec bouton **Réessayer**.
- **Réglages** : compte lié, déconnexion, interrupteur du bloqueur, informations de version.
- **Mini-lecteur flottant** : au-dessus de la barre de navigation, pastille MUTE pendant les pubs, masqué quand rien ne joue.
- **Lecteur plein écran** : par tap sur le mini-lecteur — pochette, progression, contrôles complets.

## Tokens de thème centralisés

Source unique de vérité : `:root` dans `src/style.css` — synchronisée avec `AGENT.md`.

| Token | Valeur | Usage |
| :--- | :--- | :--- |
| `--bg` | `#0A0A0C` | arrière-plan obsidian |
| `--surface` | `#16181D` | cartes / surfaces surélevées |
| `--accent` | `#1DB954` | vert Spotify (halo à l'état actif uniquement) |
| `--text-2` | `#9EA3AE` | texte secondaire |

Insets système : `env(safe-area-inset-*)` + `viewport-fit=cover` (équivalent WebView de `navigationBarsPadding()`).

## États UI & gestion des erreurs

- **Actif / Inactif / Pub en sourdine** : pastille dans la topbar + halo vert + waveform animé, synchronisés avec l'état Rust.
- **Erreur playlists** : carte outlined avec le message d'erreur exact de l'API + bouton **Réessayer** (idempotent).
- **Mini-lecteur inactif** : masqué proprement, aucun espace vide au-dessus de la barre inférieure.

## Anti-doublon d'installation

- `launchMode="singleTask"` sur la MainActivity : le retour OAuth `spotblockad://auth` rouvre l'instance existante.
- Retrait de `LEANBACK_LAUNCHER` (catégorie TV source de double icône sur certains launchers).
- Package `com.cypherdev.spotblockad` stable + certificat unique = mise à jour propre à chaque version.

## Pipeline de build (CI GitHub Actions)

1. `tauri android init` → scaffold généré
2. `tools/patch-manifest.py` → correctifs anti-doublon du manifeste
3. Injection de `VolumePlugin.kt`
4. Compilation Rust × 4 architectures (arm64, armv7, x86, x86_64) + Gradle
5. Zipalign + signature release v2 (keystore en secrets chiffrés)
6. **Scan VirusTotal automatique** (rapport joint à chaque release)
7. Publication dans Releases avec notes générées
