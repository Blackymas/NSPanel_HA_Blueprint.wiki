This article covers the settings in the Blueprint Automation. 

The Blueprint Automation is the central configuration element of this solution for the NSPanel.&nbsp;
In principle, the setup of the automation is self-explanatory. The individual elements of the Blueprint are described below.

&nbsp;   

# Parameters

#### ESPhome Node Name 

Refers to the ESPhome device name. **Allowed characters are "__",a-z, 0-9, but no special characters or spaces**. This is a restriction on the side of HA, since the respective entity_IDs are generated from the device name of the blueprint.

#### Language of NSPanel 

The language can be selected via the drop-down menu. Currently 26 languages are supported.

#### Nextion TFT File Folder

Can be left blank. However, it is required if a custom TFT configuration is to be used.

#### Delay

If the WiFi signal is poor, menus may not be loaded completely. If this happens, a delay in 5ms increments can be set here to compensate for this.

#### Synchronization of all values (Optional)

Light and cover pages (values) are updated continuously (may cause flickering).

#### Synchronization of all all sliders (Optional)

Light and cover pages (cover position) are updated continuously (may cause flickering).

#### Weather integration

Choose between HA own weather integration or the more accurate Accuweather.

#### Weather entity from HA

Dropdown menu to select the Weather entity to use. Example: If "Accuweather" is selected in item 7, then the entity for Accuweather must be selected here.

#### Outdoor temperature Sensor (Optional)

Optionally, the value of an outdoor temperature sensor can be used here. If no separate sensor is used, the value of the weather integration will be used.

#### Indoor Temperature Sensor (Optional)

An indoor temperature sensor is not necessary. Leave the field empty if you want to use the temperature sensor of the NSPanel. If the value of the sensor needs to be corrected, this can be done via the temperature correction for the NSPanel under HA Devices. 

#### Humidity Sensor (Optional)

Optional indoor humidity sensor.

#### Hot Water Temperature Sensor (Optional)

Optional Hot Water Sensor. 

#### Hot Water Charge (Optional)

Optional hot water switch, e.g. for a boiler.

#### Top 04 Flame

Displays a flame symbol on the home screen, e.g. when a boiler is switched on.

#### Climate to Control (Optional)

If a Climate Integration is to be controlled, it must be entered here. This can then be accessed via the temperature on the home screen of the NSPanel.

#### Climate Control optimistic Mode (Optional)

Depending on the climate control, the optimistic mode can be used for better response. The changes made are only transferred to the device when the screen is exited.

#### Activate QR Code (Optional)

Activates the QR Code Page and the QR Code Button on the home page 

#### Name "QR Code Page" (Optional)

Naming of the QR Code Page, displayed on the top left of the page.

#### QR Code content (Optional)

String, which is shown as a QR Code on the NSPanel. This can be a simple text, a URL or could also be used for a simplified login to the WiFi. Here is an example (simply change SSID and password to your credentials and either use "WPA" or "WEP"):

```WIFI:S:SSID;T:WPA/WEP;P:PASSWORD;;``` 

#### Left Button (Optional)

Left hardware button of the NSPanel.

#### Name Left Button (Optional)

Text on the screen above the left hardware button (home screen).

#### Activate Relay 1 local Fallback (Optional)

Normally, the internal relays of the NSPanels are triggered via HA. If the NSPanel loses WiFi connection or HA is down, the left hardware button can then switch relay 1 directly.

#### Right Button (Optional)

Right Hardware Button of the NSPanel.

#### Name "Right Button" (Optional)

Text on the screen above the right hardware button (home screen).

####  Activate Relay 2 local Fallback (Optional)

Normally, the internal relays of the NSPanels are triggered via HA. If the NSPanel loses WiFi connection or HA is down, the right hardware button can then switch relay 2 directly.

#### Name Button Page 1- 4

Text on the respective button screens.

#### Buttons 01 - 32 (Optional)

The buttons can be accessed by swiping on the Home Screen and their functions are completely identical.
Either the individual button pages can be accessed one after the other by swiping to the left, or the button pages can be accessed directly by swiping up, down or to the right.

The buttons are numbered as follows:

|       | Button Page 1 | Button Page 2 | Button Page 3 | Button Page 4 |
| ----- | ------------- | ------------- | ------------- | ------------- |
| Row 1 | 01 02 03 04   | 09 10 11 12   | 17 18 19 20   | 25 26 27 28   |
| Row 2 | 05 06 07 08   | 13 14 15 16   | 21 22 23 24   | 29 30 31 32   |

The following entities can be stored:

 - Light
 - Switch
 - Cover
 - Input Boolean
 - Automation
 - Button
 - Input Button
 - Scene
 - Person
 - Script
 - Binary Sensor
 - Fan

When the respective button is pressed, the corresponding page is automatically opened, e.g. the cover control for covers, etc.
For each button an own name can be specified optionally.
All buttons offer the possibility to optionally confirm the execution of the action. This can be activated or deactivated separately for each button via *"Confirm execution of the button press"*.

#### Activate Entity Pages (Optional)

This option activates the entity pages on the Home Screen. The entity pages can be used for example to display values or statuses of entities on the individual pages.

#### Entity 01 - 32 (Optional)

The entity pages can be accessed by pressing the symbol on the Home Screen and their functions are completely identical.

The entities are numbered as follows:

|       | Entity Page 1 | Entity Page 2 | Entity Page 3 | Entity Page 4 |
| ----- | ------------- | ------------- | ------------- | ------------- |
| Row 1 | 01 02 03 04   | 09 10 11 12   | 17 18 19 20   | 25 26 27 28   |
| Row 2 | 05 06 07 08   | 13 14 15 16   | 21 22 23 24   | 29 30 31 32   |

Additionally there is the possibility to choose an icon of your choice from 6896 icons.

Of course there is also the possibility to enter your own entity label and to assign a label for the 4 pages. If no entity label is set, the friendly name is taken from HA.

The currently implemented symbols can be found here: https://htmlpreview.github.io/?https://github.com/jobr99/Generate-HASP-Fonts/blob/master/cheatsheet.html

**To use the icons in the Blueprint you would have to click on the "U" on the website to copy the icon and then paste it in the Blueprint** *(Attention: Only a "strange" character is displayed, but that is correct).*

 


***

![image-20230210082420725](./(DE)-Blueprint---Einrichtung-und-Erklärung-vom-Blueprint.assets/image-20230210082420725.png)

![image-20230210082450296](./(DE)-Blueprint---Einrichtung-und-Erklärung-vom-Blueprint.assets/image-20230210082450296.png)

![image-20230210082520575](./(DE)-Blueprint---Einrichtung-und-Erklärung-vom-Blueprint.assets/image-20230210082520575.png)

![image-20230210082614749](./(DE)-Blueprint---Einrichtung-und-Erklärung-vom-Blueprint.assets/image-20230210082614749.png)

...

![image-20230210082638657](./(DE)-Blueprint---Einrichtung-und-Erklärung-vom-Blueprint.assets/image-20230210082638657.png)