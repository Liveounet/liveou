# WordPress et code pour les sites

## WordPress

1. Téléchargez l'extension sur [liveou.net/wordpress](https://liveou.net/wordpress) (fichier `liveou-player.zip`, ne le décompressez pas).
2. Dans le tableau de bord : **Extensions → Ajouter → Téléverser une extension**, choisissez le fichier puis cliquez sur **Installer maintenant** et **Activer**.
3. Dans une page ou un article, ajoutez un bloc **Code court** avec :

```
[liveou channel="NomDeLaChaine"]
```

Options les plus utilisées :

| Option | Exemple | Effet |
| --- | --- | --- |
| `width` | `width="100%"` | Largeur en pixels ou en % |
| `height` | `height="360"` | Hauteur en pixels |
| `ratio` | `ratio="9:16"` | Format de la vidéo |
| `sticky` | `sticky="0"` | Désactive la mini-fenêtre dans le coin au défilement |
| `corner` | `corner="bottom-left"` | Coin de la mini-fenêtre |
| `muted` | `muted="1"` | Démarre sans son |
| `server` | `server="monserveur.com:8000"` | Un autre serveur Liveou |

Quand le visiteur fait défiler la page et que la vidéo sort de l'écran, elle continue en petit dans un coin, avec un × pour la fermer.

La page de l'extension liste toutes les options et les solutions aux problèmes les plus courants.

## N'importe quel site (HTML)

Collez ceci dans la page et changez le nom de la chaîne :

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NomDeLaChaine" controls></liveou-player>
```

Les visiteurs regardent directement dans le navigateur et partagent la vidéo entre eux : votre site ne consomme pas de bande passante pour la vidéo.

**Site en https (cadenas) :** le serveur de la chaîne doit aussi être en https. Un serveur avec seulement une IP et un port est bloqué par les navigateurs dans un site https.

**Pas de publicité sur votre site :** le Premium pour sites supprime les publicités du lecteur pour tous les visiteurs. Mettez le code dans l'attribut `site-code` (HTML) ou `code` (WordPress).
