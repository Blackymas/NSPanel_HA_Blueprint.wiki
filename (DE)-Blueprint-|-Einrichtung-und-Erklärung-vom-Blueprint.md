# (DE) Blueprint | Einrichtung und Erklärung vom Blueprint


## In diesem Beitrag geht es um die Einstellungen in der Blueprint Automatisierung. Hier werden alle wichtigen Eingabeparameter beschrieben.

&nbsp;  
&nbsp;  

***

&nbsp;   
## Diese Lösung ist für das Sonoff NSPanel, wenn Du als Hausautomatisierungssystem den Home Assistant verwendest. 
Die Firmware des NS Panel wird überschrieben mit der ESP Home Software.
Die Blueprint Automation ist das zentrale Steuerelement dieser Lösung für den NS Panel.
&nbsp; 
Hier wird jetzt kurz jeder Punkt des Bluepanel kurz erklärt - die Bedienung ist eigentlich selbsterklärend,

&nbsp;   
# Parameter:
ESPhome Node Name:  Hier muss der ESPhome device_namen eingegeben werden. Wichtig das Trennzeichen ist hier ein Unterstrich.

Language for NSPanel: Eingabe Sprache 

Nextion TFT File Folder:  Muss nur bei individueller Konfiguration angegeben werden zB, bei selbst erstelltem TFT File

Delay:  Durch unterschiedliche Qualität der WLAN Verbindung kann es vorkommen das die Menüs nicht vollständig geladen werden.
        In diesem Fall bitte den Delay in 5ms Schritten erhöhen und das laden der Seiten überprüfen.

Synchronisation of all all values: Die Licht und Rolladen Seiten werden permanent aktualisiert (kann zum flackern führen)

Synchronisation of all all Sliders: Die Licht und Rolladen Seiten werden permanent aktualisiert (kann zum flackern führen)

Weather Integration:  Home Assistant eigene Wetter Daten oder das genauere AccuWeather kann ausgewählt werden 

Name Weather:   Bei AccuWeather wird bei der Installation ein Name generiert dieser wir hier eingegeben.

Outdoor Temperature: Es kann ein eigener Aussentemperatursensor verwendet werden.(sonst wird Temperatur aus der Weather App verwendet)


Humidity Sensor: Optionaler Aussenfeuchte Sensor


Hot Water Temperatur Sensor: Optionaler Warmwasser Sensor


Hot Water Switch: Optionaler Warmwasser Ladung Schalter

Top 04 Flame: Flamme auf der Top Seite zb. für eine Therme angezeigt (bei on)
  
Climate to Control:  Klimagerätesteuerung - durch einen Touch auf die Raumtemperatur gelangt man zur Climate Seite 

Climate Control optimistic Mode: Je nach Klimageräte Integration erforderlich

Left Button Switch: Linker Hardware Button NSPanel

Name Left Button Switch: Name wird über den Button angezeigt(Top Seite)

Right Button Switch: Rechter Hardware Button NSPanel

Name Right Button Switch: Name wird über den Button angezeigt(Top Seite)


Button 1-32

Die Button sind über einen Swipe nach rechts erreichbar und sind von der Funktion vollkommen gleich
Auf der ganz linken Seite befindet sich Button 1 und auf der rechten Seite Button 32
Es können Entitäten mit der Eigenschaft Cover, Light, Switch und Input Boolean verwendet werden.  
Beim betätigen der Button wird automatisch die richtige Setting Seite aufgerufen.
Ein Name für das Button kann angegeben werden.
&nbsp; 
![](https://user-images.githubusercontent.com/41958506/203655004-a11f5a1c-d098-4e1a-958a-0293e50000b2.png)
![](https://user-images.githubusercontent.com/41958506/203655014-e6cae9df-aaf8-4537-8165-b8f44a177d3b.png)