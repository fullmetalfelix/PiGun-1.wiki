# Overview


All cables are secured to the main board with [CDH/CDR](https://www.digikey.fi/en/products/detail/adam-tech/CDH-02/14114137?s=N4IgTCBcDaIARgAwFYDsBaAwgEQBLsTHQDls4QBdAXyA) connectors. In practice you can use any other type of connector that fits on the board.

> [!TIP]
> Avoid Dupont connectors... they do not like to stay in place!


## Power Cables


### 5V line


> [!CAUTION]
> Make sure the +5V/GND wires will connect where they are supposed to, or the Pi Zero and other electronic components will likely fry.


### 24V line


> [!CAUTION]
> Make sure the +24V/GND wires will connect where they are supposed to, or the Pi Zero and other electronic components will likely fry.



## Handle Button Cables

These cables connect buttons in the handle (trigger, reload and magazine) to the main board. They consist of two wires, which will be ultimately connected to a GPIO and the ground respectively, they are terminated on one side by the button switch and on the other side by a connector matching the one found on the main PCB.

Reload and magazine button use a 6x6x5 tactile switch, and the trigger button uses the lever action switch.
Here are approximate lengths for the wires:

| cable  | wire length | button type |
| -------- | --------- |--------- |
| trigger  | 12cm  | lever action |
| reload   | 12cm  | 6x6x5 switch |
| magazine | 12cm  | 6x6x5 switch |

> [!TIP]
> * RLD cable could use solid-core wires, so it will stay in place more easily.
> * the wires of RLD cable should be soldered to the inner side of the headers of the tactile switch or it might not fit in its slot in the handle.


## Solenoid

The solenoid terminals are usually naked wires, and need to be housed in a connector matching the one found on the [main board](https://github.com/fullmetalfelix/PiGun-1/wiki/Electronics#main-board). If the wires are longer than needed they can be trimmed.

* add picture here

