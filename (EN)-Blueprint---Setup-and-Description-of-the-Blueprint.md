This article covers the settings in the Blueprint Automation. 

The Blueprint Automation is the central configuration element of this solution for the NSPanel.&nbsp;
In principle, the setup of the automation is self-explanatory. The individual elements of the Blueprint are described below.

&nbsp;   

# Parameters

### 1. ESPhome Node Name 

Refers to the ESPhome device name. **Allowed characters are "__",a-z, 0-9, but no special characters or spaces**. This is a restriction on the side of HA, since the respective entity_IDs are generated from the device name of the blueprint.

### 2. Language of NSPanel 

The language can be selected via the drop-down menu. Currently 26 languages are supported.

### 3. Nextion TFT File Folder

Can be left blank. However, it is required if a custom TFT configuration is to be used.

### 4. Delay

If the WiFi signal is poor, menus may not be loaded completely. If this happens, a delay in 5ms increments can be set here to compensate for this.

### 5. Synchronization of all values

Light and cover pages (values) are updated continuously (may cause flickering).

### 6. Synchronization of all all sliders

Light and cover pages (cover position) are updated continuously (may cause flickering).

### 7. Weather integration

Choose between HA own weather integration or the more accurate Accuweather.

### 8. Name Weather

Dropdown menu to select the Weather entity to use. Example: If "Accuweather" is selected in item 7, then the entity for Accuweather must be selected here.

### 9. Outdoor temperature

Optionally, the value of an outdoor temperature sensor can be used here. If no separate sensor is used, the value of the weather integration will be used._

### 10. Humidity Sensor

Optional indoor humidity sensor.

### 11. Hot Water Temperature Sensor

Optional Hot Water Sensor.

### 12. Hot Water Switch

Optional hot water switch, e.g. for a boiler.

### 13. Top 04 Flame

Displays a flame symbol on the home screen, e.g. when a boiler is switched on.

### 14. Climate to Control

If a Climate Integration is to be controlled, it must be entered here. This can then be accessed via the temperature on the home screen of the NSPanel.

### 15. Climate control optimistic mode

Depending on the climate control, the optimistic mode can be used for better response. The changes made are only transferred to the device when the screen is exited.

### 16. Left button switch

Left hardware button of the NSPanel.

### 17. Name left button switch

Text on the screen above the left hardware button (home screen).

### 18. Right Button Switch

Right Hardware Button of the NSPanel.

### 19. Name Right Button Switch

Text on the screen above the right hardware button (home screen).

### 20. Name Button Page 1- 4

Text on the respective button screens.



### Buttons 01 - 32

The buttons can be accessed by swiping on the Home Screen and their functions are completely identical.
Either the individual button pages can be accessed one after the other by swiping to the left, or the button pages can be accessed directly by swiping up, down or to the right.

The buttons are numbered as follows:

 |        | Button Page 1 | Button Page 2 | Button Page 3 | Button Page 4 |
 | ------ | ------------- | ------------- | ------------- | ------------- |
 | Line 1 | 01 02 03 04   | 09 10 11 12   | 17 18 19 20   | 25 26 27 28   |
 | line 2 | 05 06 07 08   | 13 14 15 16   | 21 22 23 24   | 29 30 31 32   |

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


***

![configuration_1](./(EN)-Blueprint---Setup-and-Description-of-the-Blueprint.assets/configuration_1.png)

![configuration_2](./(EN)-Blueprint---Setup-and-Description-of-the-Blueprint.assets/configuration_2.png)

![configuration_3](./(EN)-Blueprint---Setup-and-Description-of-the-Blueprint.assets/configuration_3.png)

![configuration_4](./(EN)-Blueprint---Setup-and-Description-of-the-Blueprint.assets/configuration_4.png)



This section is covering the settings in the Blueprint Automation.    
The Blueprint Automation is the central configuration piece of this solution for the NSPanel.
&nbsp; 
In principal, setting up the automation is self explaining. Below you will find an explanation of each configuration point of the Blueprint.

&nbsp;   
# Parameter
1. **ESPhome Node Name:** Refers to the ESPhome device name. Allowed characters are a-z, 0-9, but no special characters or spaces. This is a restriction by HA, since the respective Entity_IDs are generated from the device name of the blueprint.

2. **Language for NSPanel:** The language can be selected via dropdown menu. Currently 26 languages are supported.
3. **Nextion TFT File Folder:** Can be left blank. But it is needed if you want to use your own TFT configuration.
4. **Delay**: Weak WiFi signal can lead to screens not being loaded completely. If this happens, a delay in 5ms steps can be set here to compensate for this.
5. **Synchronization of all all values:** Light and cover pages (values) are updated continuously (can lead to flickering).
6. **Synchronization of all sliders:** light and cover pages (cover position) are updated continuously (can cause flickering).
7. **Weather Integration:** Choose between HA Weather Integration or the more accurate Accuweather.
8. **Name Weather:** Dropdown menu to select the weather entity to use. Example: If "Accuweather" is selected in option 7, the entity for Accuweather must be selected here.
9. **Outdoor Temperature:** Optionally the value of an outdoor temperature sensor can be used here. If no separate sensor is used, the value of the weather integration is used.
10. **Humidity Sensor:** Optional indoor humidity sensor.
11. **Hot Water Temperature Sensor:** Optional hot water sensor.
12. **Hot Water Switch:** Optional hot water switch, e.g. for a boiler.
13. **Top 04 Flame:** Displays a flame symbol on the home screen, e.g. when a therme is switched on (On).
14. **Climate to Control:** If a Climate Integration is to be controlled, it must be entered here. This can then be accessed via the temperature on the home screen of the NSPanel.
15. **Climate Control optimistic Mode:** Depending on the climate control, the optimistic mode can be used for a better response. The value is being transmitted after leaving the screen.
16. **Left Button Switch:** Left Hardware Button of the NSPanel.
17. **Name Left Button Switch:** Text on the screen above the left hardware button (Home Screen).
18. **Right Button Switch:** Right Hardware Button of the NSPanel.
19. **Name Right Button Switch:** Text on the screen above the right hardware button (Home Screen).
20. **Name Button Page 1- 4:** Text on the respective Button Screens.  



**Buttons 01-32**
The buttons can be reached by swiping on the home screen and are identical in their function.

You can either swipe through all 4 button pages by going to the left, or directly access the pages by swiping up, down, or right.

![button_screen](./assets/button_screen.png)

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

If the respective button is pressed, the corresponding page is automatically opened, e.g. the cover control for covers, etc.
A name can be set optionally for each button.

All buttons offer the possibility to optionally confirm the execution of the action. This can be activated or deactivated separately for each button via "Confirm execution of the button press".



***

![configuration_1](./assets/configuration_1.png)

![configuration_2](./assets/configuration_2.png)

![configuration_3](./assets/configuration_3.png)

![configuration_4](./assets/configuration_4.png)