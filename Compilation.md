# Compilation

SpotBlockAd se compile normalement **tout seul en CI** — vous n'avez rien à installer. Mais voici comment compiler l'APK vous-même.

## Prérequis

- **Rust** stable (https://rustup.rs) avec les cibles Android :
  ```bash
  rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
  ```
- **Node.js** 20+
- **JDK** 17
- **Android SDK + NDK** (r27 recommandé) avec `ANDROID_HOME` et `NDK_HOME` configurés

## Build local

```bash
git clone https://github.com/CypherDev121/SpotBlockAd.git
cd SpotBlockAd
npm ci
npx tauri android init   # première fois : génère src-tauri/gen/android
cp android-plugin/VolumePlugin.kt src-tauri/gen/android/app/src/main/java/com/cypherdev/spotblockad/
npx tauri android build --apk --debug
```

L'APK debug se trouve dans `src-tauri/gen/android/app/build/outputs/apk/`.

## Build release signé (comme la CI)

1. Générez votre keystore (une seule fois) :
   ```bash
   keytool -genkeypair -v -keystore keystore.p12 -storetype PKCS12 \
     -alias spotblockad -keyalg RSA -keysize 2048 -validity 10000
   ```
2. Compilez en release :
   ```bash
   npx tauri android build --apk
   ```
3. Zipalign + signature :
   ```bash
   zipalign -p -f 4 app-universal-release-unsigned.apk aligned.apk
   apksigner sign --ks keystore.p12 --ks-key-alias spotblockad --out SpotBlockAd.apk aligned.apk
   ```

## CI GitHub Actions

Le workflow `.github/workflows/android-release.yml` s'exécute à chaque tag `v*` :

1. Setup Java 17, NDK r27c, Rust (4 cibles Android)
2. `tauri android init` puis injection du plugin Kotlin `VolumePlugin`
3. Build release universel non signé
4. Zipalign + signature via `apksigner` avec le keystore stocké en secret GitHub chiffré
5. Publication automatique dans Releases

### Secrets requis (pour un fork)

| Secret | Contenu |
|--------|---------|
| `KEYSTORE_BASE64` | keystore PKCS12 encodé en base64 |
| `KEYSTORE_PASSWORD` | mot de passe du keystore |
| `KEY_ALIAS` | alias de la clé (`spotblockad`) |

## Structure du code

```
src/                    Frontend vanilla JS (UI glass type Spotify)
  index.html            Écrans : connexion, bibliothèque, lecteur
  app.js                Logique UI — 100% textContent, anti-XSS
  style.css             Design Modern Glass
src-tauri/              Backend Rust
  src/lib.rs            État, commandes Tauri, polling, persistance
  src/spotify.rs        Client API Spotify + PKCE
android-plugin/
  VolumePlugin.kt       Plugin Android : sourdine intelligente du volume
.github/workflows/      CI de build et release
```
