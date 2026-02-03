<img width="937" height="457" alt="image" src="https://github.com/user-attachments/assets/d50bbebc-6e3d-4714-b022-48ccdd8ac36c"/>

Een lichtgevoelige weerstand of LDR (Light Dependent Resistor) is een **weerstand waarvan de waarde verandert met de hoeveelheid licht** die erop valt. 

* Veel licht → lage weerstand

* Weinig licht → hoge weerstand

Je kan deze component dus als een **analoge input** gebruiken om bv. lichtintensiteit te meten.

LDR’s vind je dan ook terug in veel dagelijkse toepassingen: Automatische straatverlichting, nachtlampjes, alarmsystemen, ...

Hoewel een LDR vaak een lange en een korte poot heeft, is hij niet gepolariseerd. Het maakt dus niet uit hoe je hem aansluit: de LDR werkt in beide richtingen hetzelfde.

### **Voorbeeldcode (CircuitPython)**

<table border="0">
 <tr>
    <td>
Test eerst de gewenste waarden van je LDR

```python 
import board
import analogio
from time import sleep

light = analogio.AnalogIn(board.GP28)

while True:
    print (light.value)
    sleep(0.5)

```

Vervolgens toepassen in code:

```python 
import board
import analogio
import digitalio
from time import sleep

light = analogio.AnalogIn(board.GP28)
led = digitalio.DigitalInOut(board.GP0)
led.direction = digitalio.Direction.OUTPUT

while True:
    if light.value > 1000: # <- gewenste waarde
        led.value = True   # LED aan bij weinig licht
    else:
        led.value = False  # LED uit bij veel licht
    sleep(1)
```
</td>
<td>
<img width="349" height="540" alt="image" src="https://github.com/user-attachments/assets/58c0486e-9e75-4e44-bba5-13c729cdb8d2" />
</td>
</tr>
</table>

