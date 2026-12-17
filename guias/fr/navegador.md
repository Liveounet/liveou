# Regarder dans le navigateur et QR code

Pas besoin d'installer quoi que ce soit pour regarder.

## Par l'adresse

- Chaînes liveou.net : `https://liveou.net/NomDeLaChaine`, ou saisissez le nom sur [liveou.net](https://liveou.net).
- Chaînes d'un serveur intégré : l'adresse affichée par l'appareil qui diffuse, par exemple `http://192.168.0.15:8090/NomDeLaChaine`.

Fonctionne dans Chrome, Safari, Firefox et Edge, sur ordinateur et téléphone. Pendant que vous regardez, le navigateur partage aussi des streams de la vidéo avec d'autres spectateurs ; dans le lecteur du site, cela peut être désactivé avec la commande dans le coin de la vidéo.

**Pas de son ?** Les navigateurs ne jouent le son qu'après un appui sur la page. Touchez le bouton du son.

## Par QR code

La personne qui diffuse touche **QR code** et montre l'écran. Les spectateurs pointent l'appareil photo de leur téléphone et ouvrent le lien.

- **En direct :** ouvre la chaîne au moment en direct.
- **Depuis le début :** ouvre depuis le début de la diffusion, si la vidéo est conservée.
- Dans le lecteur, le bouton **QR code** crée le QR code du moment exact que vous regardez.

En plus de l'adresse, le QR code contient la clé publique de la chaîne, pour que l'application vérifie que la vidéo vient bien de cette chaîne. Pour les diffusions sur serveur intégré, il contient aussi l'adresse du réseau local. La clé publique ne donne pas accès à la diffusion sur la chaîne, et les mots de passe ne figurent jamais dans le QR code.

Avec Liveou installé, le QR code s'ouvre dans l'application. Sans elle, il s'ouvre dans le navigateur.

## Cartes de chaîne

Une carte est un petit fichier `.liveou` envoyé par WhatsApp ou e-mail. En l'ouvrant, la chaîne s'ouvre dans l'application.

| Carte | S'ouvre sur |
| --- | --- |
| Carte en direct | Le moment en direct |
| Carte du début | Le début de la diffusion |
| Carte de ce moment | Le moment où regardait l'expéditeur |

Le lien `liveou.net/NomDeLaChaine?t=123` fait la même chose qu'une carte de moment, et s'ouvre sur le stream 123.
