Welcome to the STM32F4_Transportkontrollsystem wiki!

|LED	|Dauerhaft an|Langsames blinken|Schnelles blinken|
|---------|--------------------|--------------------|-------------------|
|Grün (4) (PD12)	|SD-Karte kann entfernt werden|     |Schreibzugriff auf die SD-Karte|
Orange (3) (PD13)|SD-Karte konnte nicht initialisiert werden|5x: config.ini Lesefehler|	|
Rot (5) (PD14)|Das Temperatur-Fenster wurde verlassen|     |3x: I²C-Lesefehler am Beschleunigungs-sensor|
Blau (6) (PD15)|GPS-Modul abgeschaltet|5x: GPS-Modul konnte nicht aktiviert werden|  |


Taster: einmaliges drücken User Taste schreibt neueste Daten auf SD, "wirft SD-Karte aus", deaktiviert GPS-Modul.
Sollte vor jedem Entfernen der SD oder entfernen der Stromversorgung geschehen.
Reaktivierung über Reset Taste