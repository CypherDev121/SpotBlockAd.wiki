# Utilisation

## Premier lancement

1. Collez votre **Client ID** Spotify (voir [[Configuration Spotify]]) et touchez **Enregistrer**
2. Touchez **Se connecter avec Spotify** — la page s'ouvre dans votre **navigateur** (pas dans l'app)
3. Acceptez les autorisations — vous revenez automatiquement dans SpotBlockAd, connecté

Votre session est persistante : plus besoin de se reconnecter aux lancements suivants.

## Les 4 onglets (v1.3.0)

### Accueil
- **Carte « Blocage des pubs »** : interrupteur principal, compteurs en temps réel (`N pubs bloquées · N cette session`), waveform animé quand la protection est active, pastilles `Protection en temps réel` et `Filtres à jour`
- **Chips d'action rapide** : `Statistiques`, `Filtres`, `Historique`, `Mode Éco`, `Règles` — ouvrent des fiches détaillées
- La pastille dans la barre du haut indique `Actif` (vert) / `Inactif` / `Pub en sourdine`

### Bloqueur
- Statistiques détaillées : total, session, état audio
- **Mode Éco** (bêta) : préférence pour réduire la consommation batterie
- Historique de blocage de la session (heure de chaque pub mise en sourdine)

### Playlists
- **Barre de recherche** : tapez un titre, artiste, album ou playlist — résultats en direct par catégories
- **Lecture directe** : touchez un résultat ou une playlist pour lancer la lecture dans Spotify
- En cas d'erreur de chargement, le message exact s'affiche avec un bouton **Réessayer**

### Réglages
- État du compte lié, bouton **Déconnexion**
- Interrupteur du bloqueur (synchronisé avec l'accueil)
- Informations de version

## Le mini-lecteur flottant

Visible dès qu'une musique joue, au-dessus de la barre de navigation :
- Titre, artiste, progression
- Boutons **suivant** et **lecture/pause**
- Pastille **MUTE** rouge pendant une pub
- Touchez-le pour ouvrir le lecteur plein écran (pochette, progression détaillée, contrôles complets)

## Pendant une publicité

1. SpotBlockAd détecte la pub via l'API Spotify (toutes les 3 secondes)
2. Le volume multimédia passe en sourdine **instantanément** — bannière rouge affichée
3. À la fin de la pub, votre **volume exact d'avant** est restauré
4. Le compteur s'incrémente et l'événement rejoint l'historique

## Conseils

- Laissez Spotify jouer depuis l'app Spotify normale ou depuis SpotBlockAd — la protection fonctionne dans les deux cas
- Le bouton **power** en haut à droite active/coupe la protection d'un geste
