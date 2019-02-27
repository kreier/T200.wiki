# T200 Robot car with WIFI and Bluetooth Low Energy (BLE) control

This is our upgraded sample of a remotely controlled robot at the American International School Vietnam. It has been build in March 2019. That's how it looks:

![](https://github.com/kreier/T100/blob/master/panorama.jpg)

The bluetooth module HC-05 (as well as HC-06) are only Bluetooth 2.0 but to work with iOS we need at least Bluetooth 4.0. We created the T-110 with the AR-06 BLE (Bluetooth Low Energy - Bluetooth 4.0) module. This project is [described here](../../T110).

## Materials

All materials were ordered at [CỬA HÀNG IC ĐÂY RỒI](https://icdayroi.com/). This is the list:

1. [Khung Xe Robot](https://icdayroi.com/khung-xe-robot) 68.000₫
2. [Kít RF thu phát Wifi BLE ESP32](https://icdayroi.com/kit-rf-thu-phat-wifi-ble-esp32-nodemcu-luanode32) 180.000₫
3. [Mạch điều khiển động cơ DC DRV8833](https://icdayroi.com/mach-dieu-khien-dong-co-dc-drv8833) 20.000₫ motor driver
4. [Đế test board, bread board 85x55mm](https://icdayroi.com/de-test-board-bread-board-85x55mm) 15.000₫
5. [jumper wires](https://icdayroi.com/bo-day-cam-test-board-65-soi) 19.000₫

This sums up to 302.000₫ or $13 USD. You might add a LiIon battery pack, switch and voltage display:

6. [Pin Cell 18650 4200mAh 3.7V](https://icdayroi.com/pin-cell-18650-4200mah-3-7v) 35.000 ₫
7. [Hộp đế pin 18650 loại 2 cell](https://icdayroi.com/dong-ho-do-von-volt-3-5-30v) 22.000 ₫
8. [Công tắc E-TEN1021](https://icdayroi.com/cong-tac-e-ten1021) 9.000 ₫
9. [Đồng hồ đo Vôn (Volt) 3.5-30V](https://icdayroi.com/dong-ho-do-von-volt-3-5-30v) 22.000 ₫

template

6. []() ₫
6. []() ₫

old list

1. [Arduino UNO R3 DIP](https://icdayroi.com/arduino-uno-r3-dip) 110.000₫
2. [Khung Xe Robot](https://icdayroi.com/khung-xe-robot) 68.000₫
3. [Shield L293D motor arduino](https://icdayroi.com/shield-l293d-motor-arduino) 34.000₫
4. [Module thu phát bluetooth HC-05](https://icdayroi.com/module-thu-phat-bluetooth-hc-05) 80.000₫
5. Four 10 cm cable 0.25 mm² to connect the motors to the shield
6. Three female-male jumper wire to connect the bluetooth module to the Arduino (+3.3V, GND, RX)
7. So in general: some [jumper wires](https://icdayroi.com/bo-day-cam-test-board-65-soi) 19.000₫
8. Maybe [a breadboard](https://icdayroi.com/testboard-mini-syb-170) to connect 5.000₫

This sums up to 302.000₫ or $13 USD.

## Building steps

* Assemble the robot
* Connections according to __link will follow__
* [Rename the Bluetooth chip to your unique name](Rename-Bluetooth-HC-05)

![](https://github.com/kreier/T100/blob/master/image/window-view.jpg)
