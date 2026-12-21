# Protection DNS — filtrage gratuit des pubs et traqueurs

Depuis la v1.3.2, SpotBlockAd intègre un guide pour activer le **DNS privé d'Android** avec un fournisseur gratuit filtrant les publicités.

## Comment ça marche

Le **DNS privé** (Android 9+) chiffre et filtre toutes les requêtes DNS du téléphone. Avec un fournisseur comme AdGuard DNS, les domaines connus de régies publicitaires et de pistage ne répondent plus — les pubs/traqueurs concernés ne chargent plus dans **toutes les applications** (navigateur, jeux, apps gratuites).

- ✅ Gratuit, sans compte, sans application tierce
- ✅ Sans VPN (pas de batterie perdue, pas d'icône VPN)
- ✅ Sans root, sans compte développeur
- ✅ Protection système entière

## Activation (2 minutes)

1. Dans SpotBlockAd, onglet **Bloqueur** → carte **Protection DNS**
2. Touchez **Copier** (`dns.adguard-dns.com` est copié)
3. Touchez **Ouvrir les paramètres DNS privé**
4. Choisissez **« Nom d'hôte du fournisseur DNS privé »** et collez : `dns.adguard-dns.com`
5. Validez — c'est actif immédiatement

## DNS gratuits recommandés

| Nom d'hôte | Fournisseur | Filtrage |
| :--- | :--- | :--- |
| `dns.adguard-dns.com` | AdGuard | Pubs + traqueurs |
| `family.adguard-dns.com` | AdGuard Family | Pubs + traqueurs + contenu adulte |
| `base.dns.mullvad.net` | Mullvad | Pubs + traqueurs, sans logs |
| `dns.nextdns.io` | NextDNS | Personnalisable (compte gratuit pour les listes) |

## Limite honnête — pubs audio Spotify

Les annonces **audio** de Spotify sont diffusées depuis l'infrastructure de Spotify elle-même (mêmes CDN que la musique). **Aucun DNS au monde ne peut les bloquer sans couper aussi la musique.** C'est pourquoi :

- le DNS complète la protection (régies tierces, traqueurs Spotify, pubs des autres apps) ;
- la sourdine automatique des pubs Spotify reste assurée par la **détection en temps réel** de SpotBlockAd (API Spotify).

## Restrictions API Spotify 2026 — ce qu'il faut savoir

Depuis février 2026, le mode Personnel (ex-Development) de l'API Spotify exige :
- un compte **Spotify Premium**,
- l'enregistrement du compte dans **User Management** du dashboard (propriétaire + 5 emails max),
- un seul Client ID par développeur.

Si l'app affiche une erreur **403** : vérifiez dans votre [dashboard](https://developer.spotify.com/dashboard) → votre app → **User Management** que l'email de votre compte Spotify y figure, et que vous vous connectez avec le même compte.
