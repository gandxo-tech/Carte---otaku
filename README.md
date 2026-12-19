# Carte Otaku (GANDXO)

Générateur de carte d'identité d'otaku. Un seul fichier de code : `index.html`.
Les fonds sont dans `fonds/` : 6 SVG maison et 6 photos JPEG (1200 px). Les captures de contrôle sont dans `captures/`.

## Utilisation
1. Remplir le formulaire, choisir une photo, cliquer sur « Rogner la photo ».
2. Choisir une couleur, un fond et un autocollant (haut gauche, haut droite ou bas droite).
3. « Générer ma carte », puis « Télécharger en PNG » (1320 × 860 px).

## Contenu gratuit et contenu à vie
- Gratuit : 12 couleurs, 3 fonds SVG (Néon, Crépuscule, Cerisiers), téléchargement PNG.
- Accès à vie : 3 fonds SVG (Énergie, Lune, Éclair), 6 fonds photo, 6 autocollants.
- Les autocollants sont des SVG écrits dans `index.html` (aucune image externe, aucun droit à payer).

## Photos Unsplash
Crédits des 6 photos (licence Unsplash, usage commercial autorisé) :

| Fichier | Sujet | Auteur |
| --- | --- | --- |
| `photo-shibuya.jpg` | carrefour de Shibuya, néons | Jezael Melgoza |
| `photo-ruelle.jpg` | ruelle de Tokyo, lanterne | Alex Knight |
| `photo-sakura.jpg` | cerisiers en fleurs, lanternes | Zhaoli JIN |
| `photo-etoiles.jpg` | Voie lactée sur la montagne | Benjamin Voros |
| `photo-ruevide.jpg` | rue de ville vide, la nuit | Ian Valerio |
| `photo-train.jpg` | rue japonaise étroite, train | Andre Benz |

Les fichiers `-t.jpg` sont des miniatures pour le sélecteur. La photo complète ne se charge qu'au clic.
Unsplash ne fournit pas d'illustrations d'anime : les personnages sous licence (Naruto, Luffy…) ne sont pas utilisés.

## Accès à vie (Chariow)
Tout se règle en haut de `index.html` :

```js
const CHARIOW_URL = "";              // lien du produit Chariow — vide = bouton masqué
const LIFETIME_CODE_HASHES = [...];  // hash SHA-256 des codes d'accès
```

- Tant que `CHARIOW_URL` est vide, le bouton d'achat est masqué.
- Le déblocage se fait par un code. Chariow envoie le code après le paiement.
- Pour créer un code : ouvrir la console du navigateur et taper `otakuHash("MON-CODE")`,
  puis coller le hash dans `LIFETIME_CODE_HASHES`.
- L'accès est mémorisé dans le navigateur (`localStorage`). Un lien `?code=MON-CODE`
  débloque aussi le site, pratique pour un lien de livraison Chariow.
- Limite connue : un site statique ne peut pas vérifier un paiement. Un code partagé
  fonctionne pour tout le monde.

## Langues
Six langues : fr, en, es, fil, mg, ar (avec passage en RTL).
