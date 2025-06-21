# 🔌 Capteur de Tension – Fonctionnement et Intégration

Un **capteur de tension** de chez *RobotShop*, comme le **DFRobot SEN0161** ou le **capteur 25V analogique**, permet de mesurer des tensions supérieures à celles tolérées par un microcontrôleur (ex. **Arduino**, **ESP32**, etc.) en les ramenant dans une plage sécuritaire grâce à un **diviseur de tension résistif**.

---

## ⚙️ 1. Principe de Fonctionnement

Ce capteur repose sur un **diviseur de tension** formé de deux résistances, **R1** et **R2**, pour réduire une tension d'entrée `Vin` à une tension de sortie `Vout`, que le microcontrôleur peut lire via son **convertisseur analogique-numérique (ADC)**.

### Schéma du diviseur de tension

![Schéma diviseur de tension](https://github.com/user-attachments/assets/7001b6fd-4350-45cf-a26f-13f32281c57d)

**Formule :**

Vout = Vin × (R2 / (R1 + R2))


- `Vin` : tension à mesurer  
- `Vout` : tension envoyée à l'entrée analogique  
- `R1`, `R2` : résistances du diviseur

---

## 🧪 2. Étapes de Mesure

1. **Tension appliquée**  
   La tension `Vin` est connectée à l'entrée du capteur.

2. **Réduction de tension**  
   Le diviseur de tension réduit `Vin` pour rester sous la limite de l’ADC (souvent 5 V ou 3.3 V).

3. **Lecture ADC**  
   Le signal réduit `Vout` est envoyé à l’entrée analogique du microcontrôleur.

4. **Calcul de la tension réelle**  
   Le microcontrôleur utilise la formule inverse pour calculer `Vin` :

   ![Formule Vin](https://github.com/user-attachments/assets/59fe5fe1-1419-4030-81f7-394eeaaebe86)

Vin = Vout × ((R1 + R2) / R2)


5. **Affichage ou utilisation**  
La tension mesurée peut être affichée sur un écran LCD, envoyée via port série ou utilisée dans une logique de contrôle (ex. couper une alimentation, activer un relais, etc.).

---

## 📝 Remarques Importantes

- Les valeurs de R1 et R2 doivent être choisies en fonction de la **tension maximale attendue**.  
*Exemple :*  
Pour mesurer jusqu'à 25 V avec une sortie `Vout` de 5 V :
R1 = 30kΩ
R2 = 7.5kΩ

- Il est recommandé d’ajouter un **condensateur de filtrage** (ex. 100 nF) entre `Vout` et GND pour stabiliser la lecture analogique.

- Toujours vérifier que `Vout` ne dépasse pas la **tension maximale admissible** de l’entrée analogique (3.3 V pour ESP32, 5 V pour Arduino UNO, etc.).

---


## Exemple de code
``` cpp
const int sensorPin = A0; // Pin connecté au capteur
const float referenceVoltage = 5.0; // Voltage de référence du microcontrôleur (5v pour un arduino)
const int resolution = 1023; // 10-bit ADC resolution (0-1023)

void setup() {
    Serial.begin(115200); //Serial à 115200 baud
}

void loop() {
    int sensorValue = analogRead(sensorPin); //lire l'entrée analogique
    float voltage = (sensorValue * referenceVoltage) / resolution; // convertir en voltage
    
    Serial.print("Voltage: ");
    Serial.print(voltage);
    Serial.println(" V");
    
    delay(500); 
}
```
Cette exemple est disponibe sous le nom voltmetre_mega.ino