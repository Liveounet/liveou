# Façons de diffuser : avec et sans serveur

Liveou diffuse de cinq façons. Toutes utilisent la même application (Liveou Broadcast), et les spectateurs utilisent le même lien ou QR code. La différence, c'est **le chemin par lequel la vidéo arrive** aux spectateurs.

| Façon | Qui peut regarder | Internet nécessaire ? | Passe par liveou.net ? |
| --- | --- | --- | --- |
| 1. Réseau local | Ceux qui sont sur le même Wi-Fi | Non | Non |
| 2. Internet, ouverture automatique | Tout le monde | Oui | Non |
| 3. Internet, port redirigé sur le routeur | Tout le monde | Oui | Non |
| 4. Tunnel gratuit | Tout le monde, pendant 60 minutes | Oui | Non |
| 5. Serveur liveou.net | Tout le monde | Oui | Oui |

Dans les façons 1 à 4, l'appareil qui diffuse est lui-même le serveur (**serveur intégré**). Dans la façon 5, liveou.net est le point de rencontre (**serveur externe**).

Dans tous les cas, les spectateurs partagent aussi des streams de la vidéo avec les autres spectateurs. C'est pourquoi l'appareil qui diffuse n'a pas besoin d'envoyer la vidéo entière à chaque personne.

## 1. Réseau local (sans internet)

Idéal pour : église, école, événement, maison, magasin. Fonctionne même sans internet, tant que tout le monde est sur le même Wi-Fi.

1. Dans Liveou Broadcast, choisissez **Serveur intégré (sur cet appareil)**.
2. Laissez **Ouvrir à internet** décoché.
3. Touchez **Démarrer la diffusion**.
4. Montrez le **QR code** ou envoyez l'adresse affichée dans « Adresse pour les spectateurs (même Wi-Fi) », du type `http://192.168.0.15:8090/MaChaine`.

Les personnes sur le même Wi-Fi ouvrent l'adresse dans le navigateur ou dans Liveou Player.

## 2. Internet sans serveur : ouverture automatique

L'appareil qui diffuse devient accessible depuis internet sans passer par liveou.net.

1. Choisissez **Serveur intégré**.
2. Cochez **Ouvrir à internet**. Le port est réglé sur **automatique**.
3. Touchez **Démarrer la diffusion**.

L'application demande au routeur d'ouvrir un port (cela marche sur la plupart des routeurs domestiques). Si cela fonctionne, deux adresses apparaissent : une pour internet et une pour le même Wi-Fi. La ligne **Portée** indique si l'ouverture a réussi.

Si la Portée indique que l'ouverture a échoué, utilisez la façon 3 ou 4.

## 3. Internet sans serveur : rediriger un port du routeur

Quand l'ouverture automatique ne marche pas, ou si vous préférez un port fixe.

1. Choisissez **Serveur intégré** et cochez **Ouvrir à internet**.
2. Touchez l'icône de réglage à côté et remplacez **automatique** par **port**. Saisissez un port, par exemple `8090`.
3. Dans l'interface de votre routeur, cherchez « Redirection de ports », « Port forwarding » ou « Serveur virtuel » et créez une règle :
   - port externe : `8090-8091`
   - port interne : `8090-8091`
   - adresse interne : l'IP de l'appareil qui diffuse (elle apparaît dans l'adresse du même Wi-Fi, par exemple `192.168.0.15`)
   - protocole : TCP et UDP
4. Touchez **Démarrer la diffusion**.

Astuce : sur le routeur, réservez l'IP de l'appareil qui diffuse (« DHCP statique » ou « Réservation d'IP »), pour que la règle reste valable après un redémarrage.

Certains fournisseurs n'attribuent pas d'adresse publique au domicile (CGNAT). Dans ce cas aucun port ne s'ouvre, et la solution est la façon 4 ou 5.

## 4. Tunnel gratuit (60 minutes)

Pour les réseaux qui ne permettent pas d'ouvrir de ports : réseaux d'entreprise, 4G, CGNAT.

1. Choisissez **Serveur intégré**.
2. Cochez **Pas d'accès externe ? Créer un tunnel gratuit (60 min)**.
3. Touchez **Démarrer la diffusion**.

L'adresse internet est valable 60 minutes. Ensuite, les personnes hors du Wi-Fi ne reçoivent plus rien.

## 5. Serveur liveou.net

Le moyen le plus simple de toucher tout le monde, sans toucher au routeur.

1. Choisissez **Serveur externe** et gardez `liveou.net`.
2. Touchez **Démarrer la diffusion**.
3. La chaîne se trouve sur `https://liveou.net/MaChaine`.

Options :

- **Ne pas envoyer les vidéos au serveur :** liveou.net ne fait que présenter les appareils les uns aux autres, et la vidéo circule seulement entre eux. Un spectateur qui ne peut se connecter directement à personne risque de ne rien recevoir.
- **Revenir en arrière :** quand les vidéos sont envoyées au serveur, les spectateurs peuvent reculer dans la chaîne et la **carte du début** fonctionne.
- Les chaînes liveou.net peuvent afficher des publicités. Premium supprime les publicités.

Vous pouvez aussi utiliser votre propre serveur Liveou à la place de liveou.net : saisissez son adresse dans le champ du serveur externe.

## Utiliser la même chaîne sur plusieurs appareils

Pour diffuser la même chaîne tantôt depuis le téléphone, tantôt depuis l'ordinateur :

1. Sur l'appareil qui diffuse déjà, ouvrez **Utiliser cette chaîne sur plusieurs appareils** et touchez **Générer un code pour un autre appareil**.
2. Sur le nouvel appareil, saisissez le code et touchez **Autoriser**.

Le code est valable quelques minutes et une seule fois. Un seul appareil diffuse à la fois ; utilisez **Reprendre la diffusion sur cet appareil** pour changer.

## Mot de passe

Une chaîne protégée par mot de passe a une vidéo chiffrée, et seuls ceux qui connaissent le mot de passe peuvent la voir. Le mot de passe reste sur les appareils et n'est pas envoyé au serveur. Il ne figure jamais dans le QR code ni dans le lien : les spectateurs le saisissent.
