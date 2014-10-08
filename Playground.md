BT Stack:
Your choice of Bluetooth stack will affect which FM apps can work. For the stock FM app I believe you have to run the Broadcom proprietary BT stack. For the CM FM app you must run the open source Bluez BT stack.

My FM app can work like the CM app when BT is on, using the Bluez stack that supports hcitool or direct BT sockets via a daemon. When BT is off my app can write directly to the HCI UART for Broadcom devices. This allows it to work on devices with the proprietary stack, or with BT off.


Any way to implement this in FM driver of LegacyXperia?