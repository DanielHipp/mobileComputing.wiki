Matritzen aus der FH sind über I²C ansprechbar. Adressen sind default 0x70, bei einer Matrix sollten die Pins A0 verbunden werden, wodurch sich dessen Adresse auf 0x71 ändert und somit zwei Matritzen "Paralell" angesprochen werden können. Ein Beispiel dazu ist [hier](https://learn.adafruit.com/adafruit-led-backpack/changing-i2c-address) zu finden.
Die Adresse kann im Beispielcode in examples/matrix8x16_test.py über:
```Python
display = Matrix8x16.Matrix8x16(adresse=0x71)
```
angepasst werden.