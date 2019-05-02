# Présentation de Meteo et Horaires de priere

**Meteo et Horaires de priere** est une application Android  qui permet d’avoir des informations sur la météo telles que:
* 	la température actuelle,
* 	la température maximale ,
* 	la température minimale,
* 	la température des cinq prochains jours,
* 	l'humidité,
* 	la vitesse du vent,
* 	l'heure de lever du soleil,
* 	l'heure de coucher du soleil,
et les horaires de prière.


Au démarrage, l ‘application géolocalise l’utilisateur et lui affiche la date du jour, la température du jour , 
 les températures minimale et maximale du jour. En plus elle fournit les prévisions de la météo des cinq prochains jours.
Au clic du bouton "PLUS DETAILS", l’utilisateur pourra  consulter en détails la météo du jour c’est-à-dire la température, l’humidité les heures de lever et de coucher du soleil, la latitude , la longitude et la vitesse du vent.
De même le clic au bouton "HEURES DE PRIERE" ramène l’utilisateur à une autre activité qui affiche les cinq heures de prière de la journée.

##  Récupération de la Météo

L’application utilise l’API Reverse Géocoding(https://developers.google.com/maps/documentation/geocoding/intro#ReverseGeocoding) de Google qui permet de récupérer à partir de coordonnées géographiques la ville et le pays actuels de l’utilisateur.
Ces deux informations(ville et pays) sont transmises à Open Weather Map(https://openweathermap.org/) qui est un service de météo qui dispose de fonctionnalités gratuites et payantes.

 ## Récupération Horaires de prières
Les horaires de prières (en UTC) sont récupérées depuis https://aladhan.com/prayer-times-api. L'api nous renvoie les horaires de priere de l'ensemble des jours du mois. Grace a des fonctions utilitaires qui nous renvoient la date courante, nous recuperons les heures de priere de la date du jour.

## Captures d'écran
`<p align="center">
  <img src="https://github.com/ugbsenegal/team8/blob/master/capture2.jpg" alt="Ecran Accueil" style="width:100%">
</p>`

`<p align="center">
  <img src="https://github.com/ugbsenegal/team8/blob/master/capture1.jpg" alt="Ecran Accueil" style="width:100%">
</p>`

`<p align="center">
  <img src="https://github.com/ugbsenegal/team8/blob/master/capture3.jpg" alt="Ecran Accueil" style="width:100%">
</p>`

## Vidéo démo
`<p align="center">
  <a href = "https://www.youtube.com/watch?v=M_d6xmyNO3A&feature=youtu.be"><img src="https://github.com/ugbsenegal/team8/blob/master/image.jpg" alt="UgbMeteo Presentation" style="width:100%">
</p>`

# Test de l'application
L'application a été installée et testée sur un périphérique physique. Les valeurs affichées pour la météo ont été vérifiées dans le site d'Open Weather Map et il y a concordance de même que pour les heures de prières. Pour les températures minimale et maximale des prochains jours, l'api nous renvoie 8 valeurs pour chacune des températures. On prend le minimum des 8 valeurs minimales pour la température minimale, de même  que pour la température maximale.

## Fichier .apk : 
https://github.com/ugbsenegal/team8/raw/master/UgbMeteo.apk
## Auteurs :
### Mouhamadou Lamine Diakhame
![Mouhamadou Lamine Diakhame](https://github.com/ugbsenegal/team8/blob/master/mld.jpg)

### Ndeye Khady Aidara
![NKA](https://github.com/ugbsenegal/team8/blob/master/Imnka.jpg)

# Références
* [Google Developers](https://developer.android.com/training/location/retrieve-current)
* [Stack Overflow](https://stackoverflow.com/)

# Source des images
* [http://ognature.com/mountain-sky-sunset-cloud-yellow-evening-wallpaper-free/](http://ognature.com/mountain-sky-sunset-cloud-yellow-evening-wallpaper-free/)
* [https://www.freeiconspng.com/img/11063](https://www.freeiconspng.com/img/11063)


