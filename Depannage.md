# Dépannage

## La connexion Spotify échoue

### "Client ID invalide"
Le Client ID fait exactement **32 caractères** alphanumériques. Vérifiez que vous n'avez pas copié d'espace avant/après.

### "Erreur: INVALID_CLIENT / redirect_uri mismatch"
Le redirect URI déclaré dans votre Dashboard Spotify doit être **exactement** :
```
spotblockad://auth
```
Vérifiez les majuscules/minuscules et l'absence d'espace ou de slash final.

### La page Spotify s'ouvre mais ne revient pas dans l'app
- Attendez la fin du chargement : la redirection `spotblockad://auth` doit ouvrir l'app automatiquement
- Si Android demande "Ouvrir avec", choisissez **SpotBlockAd**
- Réessayez : le flux PKCE expire après quelques minutes

## Les pubs ne sont pas bloquées

1. Vérifiez que l'interrupteur **Blocage des pubs** est activé
2. Vérifiez que le voyant est **vert** (connecté) — si gris, reconnectez-vous
3. Spotify doit être **en train de jouer** — la détection repose sur l'API "currently playing"
4. La détection interroge l'API toutes les 3 secondes : une pub peut être audible pendant **1 à 3 secondes** avant la coupure. C'est une limitation inhérente à l'API Spotify.
5. Si l'écran du téléphone est éteint depuis longtemps, Android peut suspendre l'app : désactivez l'optimisation de batterie pour SpotBlockAd (*Paramètres → Applications → SpotBlockAd → Batterie → Sans restriction*)

## Le volume ne revient pas

Le volume est restauré automatiquement dès que la musique reprend. Si vous quittez l'app pendant une pub muettée, remontez simplement le volume manuellement — la prochaine session repartira normalement.

## "Aucun appareil Spotify actif"

Lancez d'abord la lecture dans l'**application Spotify officielle**. SpotBlockAd pilote Spotify à distance via l'API Connect — il ne lit pas la musique lui-même.

## Les boutons play/pause ne font rien

Le contrôle de lecture à distance nécessite **Spotify Premium** — c'est une limitation imposée par Spotify, pas par SpotBlockAd. La détection et le blocage des pubs, eux, fonctionnent en compte Free.

## Les playlists n'apparaissent pas

- Patientez quelques secondes après la connexion
- Vérifiez que vous avez bien accepté tous les scopes sur la page d'autorisation Spotify
- Déconnectez-vous puis reconnectez-vous pour forcer un nouveau token

## L'app se déconnecte

Le token Spotify expire après 1 heure mais est **renouvelé automatiquement**. Si vous êtes déconnecté malgré tout, reconnectez-vous une fois — le refresh token sera régénéré.
