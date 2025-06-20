Le Feather ESP32 V2 est une carte de développement compacte et puissante basée sur un ESP32-WROOM-32. Elle s’inscrit dans l’écosystème Feather d’Adafruit, compatible avec une large gamme de FeatherWings pour une extension rapide.

### Caractéristiques techniques
| Élément | Détail |
| -------- | ------- |
| Architecture | Dual-core Xtensa LX6, 32-bit, jusqu’à 240 MHz |
| RAM | 520 Ko de SRAM |
| Flash | 4 Mo (SPI flash) |
| Wi-Fi | 802.11 b/g/n intégré |
| Bluetooth | BLE 4.2 (Classic & Low Energy) |
| Connection USB | USB-C natif avec CH9102F (remplace CP2104) |
| Régulateur de tension | 3.3 V 500 mA (LDO, faible bruit) |
| GPIO | 21 broches utilisables, dont : UART, I2C, SPI, ADC, DAC, PWM, etc. |
| Alimentation | Via USB-C ou LiPo (3.7 V) avec chargeur intégré |
| Connecteur LiPo | JST-PH 2 mm avec recharge automatique |
| Dimensions | 51 x 23 mm |

### Mode deep-sleep

Le mode deep-sleep permet au feather d'éteindre certaines de ses fonctionnalité (comme la communication par WIFI).
Lorsque qu'il entre dans cette état il est possible de le "réveiller" soit avec un minuteur soit directement en envoyant un signal. 

Voici un exemple de code qui permet d'entrer et de sortir du deep-sleep
```cpp
    ina260.setAlertType(INA260_ALERT_UNDERVOLTAGE); 
    ina260.setAlertLimit(100.0);  // mV
  
    esp_sleep_enable_ext0_wakeup(GPIO_NUM_33, 1);  // Se réveille quand GPIO 33 est HIGH

    ...

    if (ina260.readBusVoltage() < 100.0) {
      if (!lowPower) {
        lowPowerStartTime = millis();
        lowPower = true;
      } else if (millis() - lowPowerStartTime >= 60000) {
        Serial.println("Power has been below 100mW for 1 minute. Entering deep sleep.");
      
        delay(100);

        // configuration de la source de réveille
        //esp_sleep_enable_ext0_wakeup(GPIO_NUM_33, 0);  // ALERT or button pin, LOW trigger

        // dodo
        esp_deep_sleep_start();
     }
```
### Raison de son utilisation dans le projet

Le feather ESP32-V2 comporte plusieurs fonctionnalité qui le rendent avantageux dans ce cas de figure: 
- Son module Wi-Fi peut se connecter aux réseaux qui utilise WPA2 Enterprise.
- Il peut utiliser le protocole I2C (protocole largement utiliser par les capteurs d'adafruit).
- Il possède un mode deep-sleep qui limite sa consommation d'énergie.

