Description de l'api de Pixelcanvas.io

| Url           | Méthode        | Description  |
| ------------- |:-------------:| -----:|
| pixelcanvas.io/api/ws     | GET | Récupère l'ip du Websocket |
| pixelcanvas.io/api/pixel    | POST     |   Envoi un pixel |
| pixelcanvas.io/api/bigchunk/??.??.bmp | GET     |    Créer une capture de la zone à ensuite décrypter |
| pixelcanvas.io/api/online | GET      |    Récupère le nombre de joueur en ligne |
| pixelcanvas.io/api/me | POST      |    Récupère information utilisateur (ip, type connexion, région, centre, cooldown) |

Requête type pour les requêtes POST:

`{"x":0,"y":0,"z":0,"color":0,"fingerprint":"1d9c45e5c4456d87ecddaaaf41de9d99","token":null}`

### Update du 10/07/2017
Le site utilise un paramètre z pour bloquer les bots. Z se ccalcule en additionnant x et y.