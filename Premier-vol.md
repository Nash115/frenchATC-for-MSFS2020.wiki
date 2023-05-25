Besoin d'aide ? [Envoyez nous un message](https://github.com/Nash115/frenchATC-for-MSFS2020/discussions/new?category=help) pour que l'on puisse vous aider.

# Lancer un vol

Avant de lancer le mod, installez les librairies nécessaires avec le fichier "librairies_installer.bat".

Pour lancer le mod, lancez le fichier "atc.py" avec python 3.

Après avoir installé le mod et l'avoir lancé ainsi que flight simulator, vous pourrez lancer un vol comme à votre habitude et profiter de l'ATC en Français et avec une reconnaissance vocale. **N'oubliez pas de mettre l'immatriculation de votre avion sous la forme 'F-XXXX' (ici 'F-HIMI' donc d'indicatif d'appel 'fox mike india')**
<p align="center">
  <img src="https://user-images.githubusercontent.com/72687027/211382255-64e38c61-e366-4ef4-9c31-96eaec2b620f.png">
</p>

**Pour vous aider, vous pouvez lire le fichier 'phraséologie.txt' afin de connaitre les mots à employer pour vous faire comprendre par l'ATC.**

# Ajouter un aéroport 

Cependant, ce mod est au début de son développement. C'est pour cela qu' il y a de fortes chances que vous ne puissiez pas voler sur l'aéroport de votre choix. Cependant ce projet est libre et open source ! Vous pouvez demander à la communauté où au créateur de l'[aide](https://github.com/Nash115/frenchATC-for-MSFS2020/discussions/new?category=need-a-new-airport) pour pouvoir ajouter votre aéroport, mais également le créer vous même.

**Pour ajouter les fichiers de votre aéroport :**
## Positions fréquences radios
- Dans le dossier '/assets' vous trouverez le fichier 'airports-locations.json'. Ce fichier contient les positions des zones radios de tout les aéroports. Pour en ajouter, ajoutez une ligne de la même manière que les autres. Voici une description des paramètres attendus :


<code>
    - latitude1 & longitude1 : correspond aux positions géographiques du point "en haut à gauche" du carré représentant la zone dans laquelle sera disponible la fréquence.
    - latitude2 et longitude2 : correspond aux positions géographiques du point "en bas à droite" du carré représentant la zone dans laquelle sera disponible la fréquence.
    - OACI : Le code OACI de l'aéroport concernant cette fréquence
    - type : le type de fréquence que cela représente :
        - grd : fréquence sol (ground)
        - twr : fréquence tour (tower)
        - app : fréquence approche (approach)
        - all : fréquence sol, tour et approche (cela permet d'utiliser une seule zone pour les 3 fréquences qui peuvent être identiques ou différentes)
        - auto : fréquence d'auto information (fonctionne de la même manière que 'all' mais permet d'avoir une fréquence sans contrôleur)
</code>
**Chaque aéroport doit avoir une fréquence sol et une fréquence tour, même si elles sont identiques**

## Fichiers informations aéroports
- Dans le dossier '/assets/airports' vous trouverez le fichier 'example.json' Copiez le et donnez lui le nom du code OACI de votre aéroport (exemple : "LFPO.json"). Ce fichier contiendra toutes les informations concernant votre aéroport. Modifiez le pour que les informations soient celles de votre aéroport. Voici une description des paramètres attendus :

<code>
- name : nom de l'aéroport
- OACI : code OACI de l'aéroport
- rwyTakeoff : piste dédiée aux décollages ex:  "rwyTakeoff":"17",
- rwyLanding : piste dédiée aux atterrissages ex:  "rwyLanding":"04L",
- runways : attribue aux pistes les points d'arrêts nécessaires
    - a chaque piste est attribuée un ou plusieurs points d'arrêts : ex :
        runways:{
            "17":["Echo"],
            "04L":["Alpha","Delta"]
        }
- frequency: définie les fréquences concernant l'aéroport
    - grd : fréquence sol (ground) ex :  "grd":"121.805"
    - twr : fréquence tour (tower) ex :  "twr":"118.625"
    - app : fréquence approche (approach) ex :  "app":"118.625"
</code>


# Participez au projet 

Une fois votre fichier créé, si vous le désirez, vous pouvez simplement le partager à la communauté grâce à github ou alors l'envoyer dans la [discussion dédiée](https://github.com/Nash115/frenchATC-for-MSFS2020/discussions/new?category=new-airport-created-by-community)
Merci pour votre aide !
