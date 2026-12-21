# Utilisation

## Vue d'ensemble

Une fois connecté, l'écran principal affiche :

```
┌──────────────────────────┐
│ S SpotBlockAd      ● ⏻   │  ← barre supérieure + statut
│ ┌──────────────────────┐ │
│ │ Blocage des pubs [◉] │ │  ← interrupteur du bloqueur
│ └──────────────────────┘ │
│ Playlists                │
│ ┌──────────────────────┐ │
│ │ ▣ Ma playlist    ▶   │ │  ← vos playlists Spotify
│ │ ▣ Autre mix      ▶   │ │
│ └──────────────────────┘ │
│ ┌──────────────────────┐ │
│ │ ♪ Titre en cours  ▶  │ │  ← mini-lecteur
│ └──────────────────────┘ │
└──────────────────────────┘
```

## Le blocage des pubs

- L'interrupteur **Blocage des pubs** active/désactive la protection
- Quand une pub Spotify commence : une **bannière rouge** apparaît et le son est **coupé automatiquement**
- Quand la musique reprend : votre **volume exact d'avant** est restauré
- Le compteur de pubs bloquées (total + session) est visible dans le lecteur plein écran

> ⚠️ Spotify doit être **en train de jouer** sur le même appareil (ou un appareil connecté) pour que la détection fonctionne.

## Les playlists

- La liste affiche vos 50 premières playlists Spotify
- **Touchez une playlist** (ou son bouton ▶) pour la lire sur votre appareil actif *(nécessite Premium — limitation Spotify)*

## Le lecteur

- **Mini-lecteur** (en bas) : titre, artiste, progression, bouton lecture/pause
- **Touchez le mini-lecteur** pour ouvrir le lecteur plein écran :
  - Grande pochette d'album
  - Barre de progression avec temps écoulé / total
  - Boutons ⏮ précédent, ▶/⏸ lecture/pause, ⏭ suivant
  - Statistiques de blocage des pubs
- Touchez en dehors ou la flèche ▼ pour refermer

## Le voyant de statut

| Couleur | Signification |
|---------|---------------|
| ⚫ gris | Déconnecté |
| 🟢 vert | Connecté, musique en cours |
| 🔴 rouge | Publicité détectée — sourdine active |

## Déconnexion

Le bouton ⏻ en haut à droite efface la session et le Client ID enregistrés localement.
