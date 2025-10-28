## Utilized chips
- RP2040 (Raspberry Pi Pico)
- nRF24L01+ (Wireless Chip)
- PCF8574 (I/O Expander)
- TP4056 (Power Management)


## Previous SoC considerations
- atmega32u4 for the controller (though it could prove to be hard if gyroscope functionality were to ever be implemented)
- rp2040 (could be overkill, though the gp2040 is a similar product that works)
- [nRF54L15](https://www.nordicsemi.com/Products/nRF54L15)


## Wireless chip considerations
- nRF24L01+ (2.4ghz module, can’t see another alternative, though the logitech mouses use them)

## Power management considerations
- TP4056


## Receiver I/O
- Sync button
- Status LED


## Transmitter I/O
- Up to 18 buttons (4 directional, 4 face buttons, 2 bumpers, 2 sticks, start, select and 4 paddles)
- 4 analog (2 sticks and 2 triggers) 
- Vibration Motors
- Gyro
- PS4 touch

### To check
- Waratah - HID generator
- BQ24072 - Charging chip
- JST PH battery connector
- Learn about buck boost converter - 3.3v to 5v
