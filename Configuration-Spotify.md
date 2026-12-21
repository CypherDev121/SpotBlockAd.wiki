# Configuration Spotify

SpotBlockAd utilise l'**API officielle Spotify** pour détecter les publicités. Pour des raisons de sécurité et de respect des quotas Spotify, **chaque utilisateur crée sa propre application Spotify** (gratuit, 2 minutes) — c'est la méthode recommandée pour les apps open source utilisant PKCE.

## Étape 1 — Créer l'application Spotify

1. Ouvrez https://developer.spotify.com/dashboard et connectez-vous avec **votre compte Spotify**
2. Cliquez sur **Create app**
3. Remplissez :
   - **App name** : `SpotBlockAd` (ou n'importe quel nom)
   - **App description** : libre
   - **Redirect URI** : **`spotblockad://auth`** ⚠️ exactement, sans faute
   - **Which API/SDKs** : cochez **Web API**
4. Sauvegardez

## Étape 2 — Copier le Client ID

Sur la page de votre app, copiez le **Client ID** (32 caractères, lettres et chiffres).

> Le Client ID **n'est pas un secret** : il identifie l'application publiquement. Le flux PKCE utilisé par SpotBlockAd ne repose sur aucun client secret.

## Étape 3 — Coller dans SpotBlockAd

1. Ouvrez SpotBlockAd
2. Sur la page de connexion, collez le Client ID dans le champ prévu
3. Appuyez sur **Enregistrer**
4. Le bouton **Se connecter avec Spotify** apparaît — appuyez dessus
5. Votre navigateur s'ouvre sur la page d'autorisation Spotify officielle : acceptez
6. Vous êtes redirigé automatiquement vers l'app, connecté !

Le Client ID et la session sont **enregistrés localement** sur votre appareil : vous n'aurez pas à recommencer.

## Scopes demandés

| Scope | Pourquoi |
|-------|----------|
| `user-read-currently-playing` | Détecter les pubs et afficher le titre en cours |
| `user-read-playback-state` | État de lecture, progression |
| `user-modify-playback-state` | Boutons lecture/pause/suivant/précédent *(nécessite Spotify Premium)* |
| `playlist-read-private` / `playlist-read-collaborative` | Afficher vos playlists |
| `user-library-read` | Bibliothèque |

> **Important** : la détection et le blocage des pubs fonctionnent avec un compte **Spotify Free**. Le contrôle de lecture (boutons play/pause/skip) nécessite **Spotify Premium** — limitation imposée par Spotify elle-même.
