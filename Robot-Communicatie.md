Communicatie met de robot gebeurt via newline terminated strings. Een newline geeft het einde van een commando aan. Vergeet dus niet om de serial monitor zo in te stellen dat deze een newline toevoegt.
## Commando's zijn van de vorm:
**command (onderdeel)(nummer parameter waarde)<br/>**
[RPSMD] ([STAM])([012] [SP] [-255-255])

### command
R: Start/hervat het programma (Run).<br/>
P: Pauzeer het programma. De huidige staat veranderd niet (Pause). <br/>
S: Stop het programma. De huidige staat gaat verloren en de robot zet zich in de beginstand (Stop). <br/>
M: Verander 1 v.d. parameters van 1 v.d. motoren (Motor).<br/>
D: Verander welke debug informatie er verzonden wordt (Debug). <br/>

### onderdeel
S: Stuur informatie over de sensoren door. <br/>
T: Stuur informatie over de staat door. <br/>
A: Stuur informatie over de afstanden door. <br/>
M: Stuur informatie over de motoren door. <br/>

### nummer
0: Nummer van main motor.<br/>
1: Nummer van emmer motor.<br/>
2: Nummer van pomp motor.<br/>

### Parameter
S: Pas de snelheid van de geselecteerde motor aan (Speed).<br/>
P: Pas het vermogen van de geselecteerde motor aan (Power).<br/>

### Waarde
-255 - 255: De snelheid van een motor kan tussen -255 en 255 ingesteld worden.<br/>
0 - 100: Het vermogen van een motor kan tussen 0 en 100 ingesteld worden.

Voorbeeld:
- Snelheid van motor 1 (emmer) veranderen naar 134:<br/>
M 1 S 134

- Pauzeer de robot:<br/>
P

- Stuur debugging informatie over de afstand, motoren en sensoren door:<br/>
D A M S

- Stuur geen debugging informatie door:<br/>
D