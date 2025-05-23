Un capteur de tension de RobotShop, comme ceux basés sur des diviseurs de tension résistifs (ex. : capteur DFRobot SEN0161 ou capteur de tension 25V), fonctionne en réduisant la tension d'entrée à un niveau mesurable par un microcontrôleur (ex. Arduino, ESP32, etc.).

1.Principe de fonctionnement
Le capteur utilise un diviseur de tension composé de deux résistances (R1 et R2) :

![image](https://github.com/user-attachments/assets/7001b6fd-4350-45cf-a26f-13f32281c57d)
 
   où :

     -Vin est la tension à mesurer,
     -Vout est la tension réduite envoyée à l'ADC (convertisseur analogique-numérique) du microcontrôleur,
     -R1 et R2 sont les résistances du diviseur.

2.Étapes de mesure

1. Tension appliquée : La tension Vin  est connectée à l’entrée du capteur.

2. Réduction de tension : Le diviseur de tension diminue Vin  pour éviter de dépasser la limite admissible du microcontrôleur (souvent 5V ou 3.3V).

3.Lecture par l’ADC : Le signal réduit Vout est envoyé à l’entrée analogique du microcontrôleur, qui convertit cette tension en une valeur numérique.

4.Calcul de la tension réelle : Le microcontrôleur applique la formule inverse pour retrouver Vin:

![image](https://github.com/user-attachments/assets/59fe5fe1-1419-4030-81f7-394eeaaebe86)


5.Affichage ou utilisation : La tension mesurée est affichée sur un écran ou utilisée pour des décisions dans le programme
