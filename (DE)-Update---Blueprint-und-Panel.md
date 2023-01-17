# (DE) Update

Dieser Artikel beschreibt den Updatevorgang für den NSPanel Blueprint sowie das Display.   

Derzeit bietet HA nicht die Möglichkeit, Blueprints direkt über das UI upzudaten. Dies muss manuell über den Editor geschehen.

Das Update des Displays kann über das UI erfolgen.

&nbsp;   

# Update Blueprint

1. Letztes Release des Blueprints von Github aus dem Repository laden.
2. Das existierende YAML File "nspanel_blueprint.yaml" im Folder ./config/blueprints/automation/Blackymas mit der neuen Version ersetzen
3. Automationen neu laden oder Home Assistant neu starten
4. Der neue Blueprint steht zur Verfügung. Bereits vorgenommene Einstellungen werden übernommen.



![BlueprintUpdate](C:\Users\Steffen Ochsenreithe\Desktop\BlueprintUpdate.PNG)

------

# Vorgehen - Update Display

1. Im Menü Einstellungen - Geräte & Services - Integrationen under der ESPHome Integration das Display auswählen

2. Unter Configuration den Switch "Update TFT Display" drücken

3. Das Display beginnt den Update Prozess und startet anschließend neu

   

   ![DisplayUpdate](C:\Users\Steffen Ochsenreithe\Desktop\DisplayUpdate.PNG)