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
1. ESPhome Node Name:  Hier muss der ESPhome device_namen eingegeben werden. Wichtig das Trennzeichen ist hier ein Unterstrich.

2. Language for NSPanel: Eingabe Sprache 

3. Nextion TFT File Folder:  Muss nur bei individueller Konfiguration angegeben werden zB, bei selbst erstelltem TFT File

4. Delay:  Durch unterschiedliche Qualität der WLAN Verbindung kann es vorkommen das die Menüs nicht vollständig geladen werden.
        In diesem Fall bitte den Delay in 5ms Schritten erhöhen und das laden der Seiten überprüfen.

5. Synchronisation of all all values: Die Licht und Rolladen Seiten werden permanent aktualisiert (kann zum flackern führen)

6. Synchronisation of all all Sliders: Die Licht und Rolladen Seiten werden permanent aktualisiert (kann zum flackern führen)

7. Weather Integration:  Home Assistant eigene Wetter Daten oder das genauere AccuWeather kann ausgewählt werden 

8. Name Weather:   Bei AccuWeather wird bei der Installation ein Name generiert dieser wir hier eingegeben.

9. Outdoor Temperature: Es kann ein eigener Aussentemperatursensor verwendet werden.(sonst wird Temperatur aus der Weather App verwendet)


10. Humidity Sensor: Optionaler Aussenfeuchte Sensor


11. Hot Water Temperatur Sensor: Optionaler Warmwasser Sensor


12. Hot Water Switch: Optionaler Warmwasser Ladung Schalter

13. Top 04 Flame: Flamme auf der Top Seite zb. für eine Therme angezeigt (bei on)
  
14. Climate to Control:  Klimagerätesteuerung - durch einen Touch auf die Raumtemperatur gelangt man zur Climate Seite 

15. Climate Control optimistic Mode: Je nach Klimageräte Integration erforderlich

16. Left Button Switch: Linker Hardware Button NSPanel

17. Name Left Button Switch: Name wird über den Button angezeigt(Top Seite)

18. Right Button Switch: Rechter Hardware Button NSPanel

19. Name Right Button Switch: Name wird über den Button angezeigt(Top Seite)
&nbsp;  


##Button 1-32

Die Button sind über einen Swipe nach rechts erreichbar und sind von der Funktion vollkommen gleich
Auf der ganz linken Seite befindet sich Button 1 und auf der rechten Seite Button 32
Es können Entitäten mit der Eigenschaft Cover, Light, Switch und Input Boolean verwendet werden.  
Beim betätigen der Button wird automatisch die richtige Setting Seite aufgerufen.
Ein Name für das Button kann angegeben werden.
&nbsp; 
&nbsp;  

***

![](https://user-images.githubusercontent.com/41958506/203655004-a11f5a1c-d098-4e1a-958a-0293e50000b2.png)
![](https://user-images.githubusercontent.com/41958506/203655014-e6cae9df-aaf8-4537-8165-b8f44a177d3b.png)