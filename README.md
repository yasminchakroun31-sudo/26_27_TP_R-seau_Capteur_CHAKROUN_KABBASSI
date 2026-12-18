# 26_27_TP_R-seau_Capteur_CHAKROUN_KABBASSI

TP Bus et Réseaux — Interfaçage STM32 & Capteurs I²C

## 1. Présentation

Ce dépôt regroupe les travaux réalisés dans le cadre de la série de TP **Bus et Réseaux (TP 1 à 5)** (C sur STM32 avec la bibliothèque HAL, et Python sur Raspberry Pi).

![Présentation générale du système](docs/images/tp_presentation.jpg)

L'échelonnement des TP est le suivant :
1. Interrogation des capteurs par le bus I²C
2. Interfaçage STM32 ↔ Raspberry Pi (UART)
3. Interface Web sur Raspberry Pi
4. Interface API REST & pilotage d'actionneur par bus CAN

---

## 2. TP 1 - Bus I²C

**Objectif :** Interfacer un STM32 avec des capteurs I²C (module IMU 10DOF intégrant le **BMP280** et le **MPU9250**). Le STM32 joue le rôle de **Master** sur le bus I²C.

![Architecture TP 1 - Bus I2C](docs/images/tp1_bus_i2c.png)

### Sommaire du TP 1

![Sommaire TP 1](docs/images/tp1_sommaire.png)

- **2.1. Capteur BMP280**
- **2.2. Setup du STM32** *(à venir)*
- **2.3. Communication I²C** *(à venir)*
- **2.4. Interfaçage de l'accéléromètre** *(à venir)*

---

### 2.1. Capteur BMP280

#### 1. Adresses I²C possibles (p. 28)

L'adresse I²C sur 7 bits est `111011x` :
- **`0x76`** (`1110110`) si la broche `SDO` est reliée à `GND`.
- **`0x77`** (`1110111`) si la broche `SDO` est reliée à `VDDIO`.

![Adresses I2C du BMP280](docs/images/bmp280/01_i2c_address.png)

---

#### 2. Registre et valeur d'identification (p. 24)

- **Registre :** `0xD0` (`id` / `chip_id[7:0]`, Read-only)
- **Valeur :** `0x58`

![Registre d'identification chip_id](docs/images/bmp280/02_chip_id.png)

---

#### 3. Registre et valeur pour le mode normal (p. 15, p. 25)

- **Registre :** `0xF4` (`ctrl_meas`)
- **Bits concernés :** `mode[1:0]` (bits 1 et 0)
- **Valeur :** `11` en binaire (`0b11`) pour `mode[1:0]`

![Table des modes de fonctionnement](docs/images/bmp280/03_mode_settings.png)

![Registre 0xF4 ctrl_meas](docs/images/bmp280/04_ctrl_meas.png)

---

#### 4. Registres d'étalonnage (p. 21, p. 24)

Les paramètres de calibration (lecture seule) sont stockés de `0x88` à `0xA1` (`calib00` à `calib25`), organisés en paires LSB / MSB (little-endian) sur 16 bits (`dig_T1` à `dig_T3`, `dig_P1` à `dig_P9`).

![Plage mémoire des registres de calibration](docs/images/bmp280/05_calib_range.png)

![Table des paramètres de calibration](docs/images/bmp280/06_calib_table.png)

---

#### 5. Registres et format de la température (Section 3.9 p. 19, Table 18 p. 24 & Section 4.3.7 p. 27)

- **Registres :** `0xFA` (`temp_msb`), `0xFB` (`temp_lsb`), `0xFC` (`temp_xlsb`)
  - `0xFA` : `ut[19:12]`
  - `0xFB` : `ut[11:4]`
  - `0xFC` (bits `[7:4]`) : `ut[3:0]` (les bits `[3:0]` du registre sont toujours à `0`)
- **Format :** Entier non signé sur 20 bits (`ut[19:0]`), transmis sur 3 octets (à reconstituer par `(temp_msb << 12) | (temp_lsb << 4) | (temp_xlsb >> 4)`).
- Il est fortement recommandé d'effectuer une lecture en rafale (*burst read*) de `0xF7` à `0xFC`.

![Lecture en rafale Data readout](docs/images/bmp280/07_data_readout.png)

![Carte des registres de température](docs/images/bmp280/08_temp_registers_map.png)

![Table des registres de température](docs/images/bmp280/09_temp_registers_table.png)

---

#### 6. Registres et format de la pression (Section 3.9 p. 19, Table 18 p. 24 & Section 4.3.6 p. 26)

- **Registres :** `0xF7` (`press_msb`), `0xF8` (`press_lsb`), `0xF9` (`press_xlsb`)
  - `0xF7` : `up[19:12]`
  - `0xF8` : `up[11:4]`
  - `0xF9` (bits `[7:4]`) : `up[3:0]` (les bits `[3:0]` du registre sont toujours à `0`)
- **Format :** Entier non signé sur 20 bits (`up[19:0]`), transmis sur 3 octets (à reconstituer par `(press_msb << 12) | (press_lsb << 4) | (press_xlsb >> 4)`).

![Carte des registres de pression](docs/images/bmp280/10_press_registers_map.png)

---

#### 7. Fonctions de compensation en entier 32 bits (Annexe 8.2, p. 45–46)

![Fonctions de compensation BMP280](docs/images/bmp280/11_compensation_functions.png)
