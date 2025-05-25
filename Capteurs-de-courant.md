## INA260

documentation officielle: https://learn.adafruit.com/adafruit-ina260-current-voltage-power-sensor-breakout
## 🔌 Capteur INA260 – Courant, Tension et Puissance (I²C)

Le **INA260** est un capteur numérique de **courant, tension et puissance** conçu par **Texas Instruments**. Idéal pour les projets embarqués, il simplifie la mesure de puissance grâce à un **shunt intégré** et une interface **I²C**.

### ⚙️ Caractéristiques techniques

- **Courant mesurable** : ±15 A (continu)
- **Shunt intégré** : 2 mΩ (précis, pas besoin de résistance externe)
- **Tension mesurée** : 0 à 36 V
- **Résolution** : 16 bits
- **Précision typique** : ±0.15 %
- **Tension d'alimentation** : 2.7 V à 5.5 V
- **Interface** : I²C (jusqu’à 1 MHz, adresse configurable)
- **Mesure directe de la puissance** : courant × tension

### ✅ Avantages

- Shunt intégré → câblage simple
- Mesure bidirectionnelle
- Très précis, même à faible courant
- Compatible 3.3 V et 5 V (Arduino, ESP32, STM32…)
- Calcul de puissance automatique côté capteur
- Facile à utiliser avec les bibliothèques Arduino / Python

### 🛠️ Connexion I²C typique

| INA260 Pin | Microcontrôleur |
|------------|-----------------|
| VCC        | 3.3 V ou 5 V     |
| GND        | GND             |
| SDA        | SDA             |
| SCL        | SCL             |
| A0 / A1    | Adresse I²C (configurable) |

### 💡 Exemple Arduino

```cpp
#include <Wire.h>
#include <Adafruit_INA260.h>

Adafruit_INA260 ina260;

void setup() {
  Serial.begin(115200);
  ina260.begin(); // Adresse I2C par défaut : 0x40
}

void loop() {
  Serial.print("Tension: ");
  Serial.print(ina260.readBusVoltage());
  Serial.println(" mV");

  Serial.print("Courant: ");
  Serial.print(ina260.readCurrent());
  Serial.println(" mA");

  Serial.print("Puissance: ");
  Serial.print(ina260.readPower());
  Serial.println(" mW");

  delay(1000);
}
```
### Raison de son utilisation dans le projet
Il permet de mesurer en même temps la tension, le courant et la puissance.

