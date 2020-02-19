# Pinout:

![](https://github.com/aindustriosa/Solar_MPPT_board/blob/master/MPPT%20PCB/images/board_pinout.png)


## Arduino Nano (orientación) 
| Pin #  | Function |
| ------ | -------- |
| 1 | TX1 |
| 2 | RX0 |
| .. | .. |
| 30 | Vin |


## JP1
| Pin #  | Function |
| ------ | -------- |
| 1 | +5V |
| 2 | Vbatt |
| 3 | Vin |

* Unindo 1-2 conectamos Vbatt  e o pin positivo dos IN con +5V da placa
* Unindo 2-3 conectamos Vbatt  e o pin positivo dos IN con Vin do Arduino

## JP2
| Pin #  | Function |
| ------ | -------- |
| 1 | +5V |
| 2 | Vout |
| 3 | Vin |

* Unindo 1-2 conectamos Vout co +5 da placa
* Unindo 2-3 conectamos Vout con Vin do Arduino

## J3
| Pin #  | Function |
| ------ | -------- |
| 1 | +5V |
| 2 | GND |
| 3 | SCL |
| 4 | SDA |
| 5 | Vout |
| 6 | Vin |

## J9 
| Pin #  | Function |
| ------ | -------- |
| 1 | nc |
| 2 | RX* |
| 3 | TX* |
| 4 | GND |
| 5 | +5V |
| 6 | nc |

*Dende o punto de vista do dispositivo a conectar

## INx/OUTx
| Pin #  | Function |
| ------ | -------- |
| 1 | GND |
| 2 | +V |
| 3 | Signal |