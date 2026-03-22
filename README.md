# LED Антидистанция 🚗💡

IoT-устройство для автомобиля, визуализирующее дистанцию до препятствий сзади с помощью цветовой индикации и текста.

## Компоненты

| Компонент | Модель | Интерфейс |
|-----------|--------|-----------|
| Платформа | Raspberry Pi 3 Model B | - |
| Датчик расстояния | VL53L0X | I2C (GPIO 2/3) |
| LED матрица | WS2812B 16x16 или 8x32 | GPIO 18 (PWM) |
| Камера | USB Webcam (Logitech C270 или аналог) | USB |

---

## 1. Схема подключения GPIO

```
                    Raspberry Pi 3 Model B
                    +---------------------+
         3.3V  [1]  | 1  3.3V        5V 2 |  5V
                  [3]  | 3  GPIO2 (SDA) GPIO3 4 |  5V
        SDA  ────────►| 5  GPIO2 (SDA) GPIO3 6 |  5V
        SCL  ────────────────────────────────►| 7  GPIO4         GND 8 |  GND
                          | 9  GND         GPIO7 10 |
                          | 11 GPIO17      GPIO8 12 |
LED_DATA ◄───────────────| 13 GPIO27     GPIO9 14 |  GND
                          | 15 GPIO22    GPIO10 16 |  3.3V
                          | 17 3.3V      GPIO11 18 |
                          | 19 GPIO10      GND 20 |
                          | 21 GPIO9     GPIO11 22 |
                          | 23 GPIO11   GPIO12 24 |
                          | 25 GND      GPIO13 26 |
                          | 27 ID_SD    ID_SC 28 |
                          | 29 GPIO5    GPIO6 30 |  GND
                          | 31 GPIO6    GPIO12 32 |
                          | 33 GPIO13   GND   34 |
                          | 35 GPIO19  GPIO16 36 |
                          | 37 GPIO26  GPIO20 38 |
                     GND  | 39 GND     GPIO21 40 |
                          +---------------------+
```

### Таблица подключения

| Компонент | GPIO Pin | Физ. Pin | Функция |
|-----------|----------|----------|---------|
| VL53L0X SDA | GPIO2 | Pin 3 | I2C Data |
| VL53L0X SCL | GPIO3 | Pin 5 | I2C Clock |
| VL53L0X VCC | - | Pin 1 | 3.3V |
| VL53L0X GND | - | Pin 6 | Ground |
| WS2812 DATA | GPIO18 | Pin 12 | PWM (SPI MOSI alternative) |
| WS2812 VCC | - | Pin 2 | 5V (внешнее питание!) |
| WS2812 GND | - | Pin 14 | Ground |

### Полная схема подключения

```
                    +---------------+
     3.3V (Pin 1) --|   VL53L0X     |
     I2C SDA (3) --►|   [Sensor]    |◄-- GPIO2 (SDA)
     I2C SCL (5) --►|               |◄-- GPIO3 (SCL)
     GND (Pin 9) --|  VCC  GND   X |-- N/C
                    +---------------+
                              |
                              | 4-wire ribbon cable
                              |
                    +---------------+
                    |  Raspberry Pi |
                    |       3       |
                    +---------------+
                              |
           GPIO12 (Pin 12/32) |
                              ▼
                    +---------------+
     5V (ext PSU) --|   WS2812B     |
               GND --| [LED Matrix]  |◄-- Data GPIO18
                    |  VCC GND  Data  |
                    +---------------+
                              |
     (Separate 5V power supply, shared GND)
```

