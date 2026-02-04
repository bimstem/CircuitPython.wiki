<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/7d0b6086-d92f-4e3c-aeec-2938126f76e8" />

## Wat is een drukknop?

Een drukknop is een schakelaar die contact maakt zolang je hem indrukt.

* Niet ingedrukt → kring open

* Ingedrukt → kring gesloten

Drukknoppen worden gebruikt voor: start/stop-knoppen, games, menu’s, ... en zijn onmisbaar in vele schakelingen.

## Hoe aansluiten (RP Pico)

<table border="0">
 <tr>
    <td>
Veel breadboard-drukknoppen hebben 4 pootjes, maar dat betekent niet dat er 4 aparte aansluitingen zijn. In werkelijkheid zijn er maar 2 elektrische contacten: gegroepeerd in 2 pootjes per groep die al onderling met elkaar verbonden zijn. Je gebruikt dus maar 2 van de 4 pootjes in je schakeling. Het maakt niet uit welk paar je kiest, zolang je één pootje uit elke groep neemt. 


Je sluit de drukknop als volgt aan:

* Eén kant van de knop → GND

* Andere kant op een digitale poort → bv GP1

* Interne pull-up actief maken in de code

</td>
<td width="536">
<img alt="image" src="https://github.com/user-attachments/assets/689639b3-fab0-49b7-a691-6b18f59b290f" />
</td>
</tr>
</table>

### Waarom hebben we een pull-up nodig?

De Pico kan niet zomaar “voelen” of een drukknop ingedrukt is.
Om dat te kunnen meten moet er altijd een klein stroompje door de pin lopen. Dat doen we met een _pull-up_. 
De pull-up verbindt de pin via een ingebouwde weerstand met 3,3 V. 
* Zolang je niet op de knop drukt, loopt dat kleine stroompje → de Pico leest 1.
* Druk je op de knop, dan wordt de pin verbonden met GND → het stroompje verdwijnt → de Pico leest 0.

Zo weet de Pico dus betrouwbaar: 1 (TRUE) = knop los; 0 (FALSE) = knop ingedrukt. 



## **Voorbeeldcode (CircuitPython)**
<table>
 <tr>
    <td>

```python 
# We importeren de nodige modules
import board
import digitalio
import time

# We stellen de pin en pin direction voor de LED in
led_0 = digitalio.DigitalInOut(board.GP0)
led_0.direction = digitalio.Direction.OUTPUT

# We stellen de pin en pin direction voor de Button in en activeren de pull-up
button = digitalio.DigitalInOut(board.GP1)
button.direction = digitalio.Direction.INPUT
button.pull = digitalio.Pull.UP

# Laat de LED knipperen als de drukknop is ingedrukt
while True:
    if button.value == False:
        led_0.value = True
        time.sleep(1)
        led_0.value = False
        time.sleep(1)
```
</td>
<td>
<img width="349" height="540" alt="image" src="https://github.com/user-attachments/assets/667dd882-0505-4a54-9bab-dc102af0d708" />
</td>
</tr>
</table>


