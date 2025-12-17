This page details the functionalities of the controller by answering some questions

The behaviors described in this page assume that:
- When a transmitter is connected, it is actively transmitting data
- When a transmitter has been paired, it will automatically try to pair to its receiver when turned on

## Receiver

### What happens when I turn on the receiver?

It should turn on the LED.

### What happens if I push the sync button on the receiver?

The LED should blink for a minute, then stay on.

### What happens if I push the sync button on the receiver and also in the transmitter?

The LED should blink for a minute, if the receiver finds the transmitter, the LED should blink 5 times rapidly, then stay on. In the computer, a notification should pop up indicating that a controller has been connected and the you should be able to control a game.

### What happens if the transmitter loses connectivity to the receiver?

In the computer, a notification should pop up indicating that a controller has been disconnected and the LED should remain on.

### What happens if the receiver is already connected to a transmitter and another, already paired, transmitter, is turned on?

The LED should remain on.

### What happens if the sync button is pressed while a transmitter is connected to the receiver?

The LED should remain on.

<br>

## Transmitter

### What happens when a transmitter is turned on?

The LED should blink for a minute, then it should turn off.

### What happens when the sync button is pushed?

The LED should blink fast for a minute, then it should blink at a slower speed, then it should turn off.

### What happens when a paired transmitter is turned on near its receiver and it has no other controllers connected to it?

The LED should blink for a minute, then it should stay on. In the computer, a notification should pop up indicating that a controller has been connected. The user should be able to control the game. 

### What happens when a paired transmitter is turned on near its receiver and another controller is connected to it?

The LED should blink for a minute, then it should turn off.
