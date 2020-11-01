# Filter
## Einleitung
Damit der genutze Verstärker nicht durch Signale außerhalb des für die Untersuchung der H1-Emissionen Interessanten Bandbereichs übersteuert wird, ist der Einsatz eines vorgeschalteten Filters notwendig. Störsignale können sein:

+ UKW Rundfunktstationen
+ technische Funknetzerke wie W-LAN, Bluetooth (2.4GHz / 5 GHz)
+ technische Funkstrecken im ISM Band (typ. 433MHz / 848 MHz)

Ein Filter soll die Frequenzselektivität der Signalkette verbessern und die die Frequenzselektivität der Antenne "unterstützen". Da eventuelle Störsignal ober- **und** unterhalb des zu untersuchenden Bandbereichs auftreten, wird als Filter ein Bandpassfilter eingesetzt. Als Mittenfrequenz des Bandpasses wird die Frequenz der H1-Emission *fs* ~= 1420 MHz gewählt. Die Bandbreite *B* ergibt sich aus der durch die Bewegung der Wasserstoffwolken entstehende Dopplerverschiebung. Aus der Literatur[1](Link zu dopplerverschiebung) ergibt sich eine Bandbreite *B* = XXX MHz
Da sich die Mittenfrequenz *fs* im unteren Bereich der Mikrowellen befindet, können diskrete Bauelemente nicht mehr ohne ihre parasitären Eigenschaften betrachtet werden. Desweiteren müssen bei einem möglichen Entwurf einer Leiterplatte die Leitungen mit dem Leitungsmodell betrachetet werden, da sich die Größe der Leiterplatte im Bereich der Wellenlänge befindet [2](QUELLE).
Im Folgenden sollen für das Filter verschiedene Realisierungsmöglichkeiten entworfen, simuliert und aufgebaut sowie der Frequenzgang vermessen werden.
Als Entwurfs- und Simulationstool kommt die freie Software [QucsStudio](http://qucsstudio.de/) zum Einsatz. Die Software enthält verschieden Tools um diverse Aufgaben aus der Elektrotechnik und Nachrichtentechnik zu bearbeiten und die Möglichkeite erstellte Schaltungen zu Simulieren. QucsStudio kompiniert verschieden frei erhältliche Programme, sodass vom Entwurf bis zu den Produktionsdaten einer Leiterplatte alles in QucsStudio realisiert werden kann.

## Anforderungen
Wie oben Beschrieben wird als Mittenfrequenz *fs* = 1420 MHz und als Bandbreite *B* = XXX MHz gewählt. Um Leistungsanpassungen zwischen den Komponenten der Signalkette zu garantieren, wird als Leitungsimpedanz *Z0* = 50 Ohm gewählt. Als physische Verbindungen kommen SMA Stecker un dBuchsen zum Einsatz. Als Platinenmaterial steht FR4 zur Verfügung, die Parameter sind in [3](Linkt zum Datenblatt) zu finden.
Um bei der Messung möglichst genaue Ergebnisse zu erzielen, sollen die Filter als Butterworth-Filter mit einem konstantem Frequenzgang im Durchlassbereich realisiert werden.
***
## Diskreter Aufbau
### Grundlagen
### Entwurf
### Simulation
### Realisierung
***
## Endgekoppelte Leitungen
### Grundlagen
### Entwurf
### Simulation
### Realisierung
***
## Seitlichgekoppelte Leitungen
### Grundlagen
### Entwurf
### Simulation
### Realisierung
### Messung des Frequenzganges
***
## Impedanzsprünge
### Grundlagen
### Entwurf
### Simulation
### Realisierung
***
## Vergleich der Filterrealisierungen