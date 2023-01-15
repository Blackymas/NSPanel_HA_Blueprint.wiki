# (EN) Blueprint | Setup and Description of the Blueprint


## In diesem Beitrag geht es um die Einstellungen in der Blueprint Automatisierung. 



&nbsp;   
The Blueprint Automation is the central configuration piece of this solution for the NSPanel.
&nbsp; 
In principal, setting up the automation is self explaining. Below you will find an explanation of each configuration point of the Blueprint.

&nbsp;   
# Parameter:
1. ESPhome Node Name:  This refers to the ESPhome device_name. Important note: please use an underscore for the name.

2. Language for NSPanel: Language selection. Currently we support EN and DE.

3. Nextion TFT File Folder:  Can be left blank and is only required if you would like to use an individual configarion, e.g. when using a custom build TFT file.

4. Delay:  If the WiFi signal is weak, it can happen that menus are not loaded completely. If this happens, please increase the delay in 5ms incremeents and verify that the pages are loading correctly.

5. Synchronisation of all all values: Light and Cover pages are being refreshed continuously (can lead the flickering)

6. Synchronisation of all all Sliders: Light and Cover pages are being refreshed continuously (can lead the flickering)

7. Weather Integration: You can select between HA own weather instance or if you want to select the more accurate AccuWeather.

8. Name Weather: If using Accuweather, the name of the Accuweather integration needs to be put here.

9. Outdoor Temperature: You can use your own outside temperature sensor. If you choose not to, the value of the weather app will be used.

10. Humidity Sensor: Optional outside humidity sensor.

11. Hot Water Temperatur Sensor: Optional hot water sensor.

12. Hot Water Switch: Optional warm water switch for boiler.

13. Top 04 Flame: This indicates a flame symbol on the first page, e.g. if a climate is being switched on.

14. Climate to Control: This leads to a climate which needs to be set up in HA first. This can be accessed on the NSPanel via the temperature on the home screen.

15. Climate Control optimistic Mode: Depending on the climate control being used, you might want to switch to optimistic mode.

16. Left Button Switch: Left Hardware Button of NSPanel

17. Name Left Button Switch: Name above the left hardware switch (Home Screen)

18. Right Button Switch: Right Hardware Button NSPanel

19. Name Right Button Switch: Name above the right hardware switch (Home Screen)
&nbsp;  


##Button 1-32
The buttons can be reached by swiping to the right and are completely identical in function
Button 1 is located on the far left and Button 32 on the far right.
Entities with the property Light, Switch, Cover, Input Boolean, Automation, Button, Input Button, Scene and Person can be used.  
When the button is pressed, the correct setting page is automatically called.
A name for each button can be specified.
&nbsp; 
&nbsp;  

***

![](https://user-images.githubusercontent.com/41958506/203655004-a11f5a1c-d098-4e1a-958a-0293e50000b2.png)
![](https://user-images.githubusercontent.com/41958506/203655014-e6cae9df-aaf8-4537-8165-b8f44a177d3b.png)