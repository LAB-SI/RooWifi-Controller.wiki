Bienvenue sur le wiki RooWifi-Controller!

# Comment fonctionne RooWifi Controller?
## Récupérer les données des capteurs.
Une carte RooWifi dispose de deux fichiers externes accessibles qui permettent aux développeurs d'effectuer une lecture des différents capteurs du robot. Il existe deux méthodes, avec le fichier XML ou le fichier JSON.
L'adresse du fichier XML est:

> http://Roomba_Wi-fi_Remote_IP/roomba.xml

L'adresse du fichier JSON est:

> http://Roomba_Wi-fi_Remote_IP/roomba.json

Chaque 500 ms, ces fichiers sont mis à jour avec les nouvelles valeurs des capteurs, vous pouvez donc retélécharger les fichiers :P

Personnellement, j'utilise le fichier XML pour obtenir des données à partir des capteurs. Vous devez utiliser ce que nous appelons un «analyseur XML» ou "XML Parser" qui extrait des valeurs à partir d'éléments spécifiques.

## Utiliser les boutons CLEAN, DOCK et SPOT.
Le périphérique dispose d'une URL accessible capable de transmettre à l'aide de la méthode GET les différents boutons du robot en tant que paramètres et renvoie une réponse en texte clair en fonction du résultat de l'opération. Il existe trois "boutons émulés" différents, vous pouvez utiliser, NETTOYER, DOCK et SPOT. Voici leurs adresses:

> http://Roomba_Wifi_Remote_IP/roomba.cgi?button=CLEAN

> http://Roomba_Wifi_Remote_IP/roomba.cgi?button=SPOT

> http://Roomba_Wifi_Remote_IP/roomba.cgi?button=DOCK

Dans votre code, vous pouvez créer des méthodes GET avec ces URL et télécharger le résultat (1 ou 0) pour apporter une réponse positive ou négative si votre Aspirateur Roomba fonctionne bien ou non.

# Contrôler son aspirateur Roomba manuellement avec un joystick.
Pour commander manuellement votre Aspirateur Roomba, vous devez utiliser la méthode exposée avant, la méthode GET. 

Tout d'abord, vousdevez déclarer à votre carte RooWifi que vous voulez contrôler manuellement ladirection de votre aspirateur Rooba avec ce lien:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=h

Pour aller droit, à gauche, avant, derrière vous, vous pouvez utiliser ces liens:

Pour alller tout droit:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=a

Pour reculer:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=l

Pour aller à gauche:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=c

Pour aller à droite:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=f

# Sources
http://www.roowifi.com/wp-content/uploads/RwRemote_User_Guide_v2_rev15.pdf (en)