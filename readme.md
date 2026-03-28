# ThermalCat driver-thing
Act as a PostScript printer and http server with POST interface
for a portable, BlueTooth, thermal printer

Original code taken from https://github.com/amber-sixel/PythonCatPrinter.git

## PY Requirements: 
* bleak
* flask
* pillow


## Installation on Linux
1. Create user bluetoothprn with home directory of /home/bluetoothprn and put all stuff there.
2. Ensure that the font files being used exists on PATH OR in the same folder as the driver
3. Copy bt_prn.service file to the /etc/systemd/system directory
4. chown -R bluetoothprn /home/bluetoothprn
5. Run systemctl start bt_prn.service

## Addendum
Another interesting take is at https://github.com/rbaron/catprinter

![](./thecat.jpg "'Cat' BT thermal printer")
