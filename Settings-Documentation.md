# Settings Documentation
**Remember to force close and restart the app to have changes applied!**

### General Options
|**Setting**|**Default Value**|**Description**|
|-----|-----|-----|
UI Zoom|100|UI Zoom
Player Weight (lbs/kg)|75|Enter user weight. This is used for calorie calculations.
Player Age|35|Enter user age. This is used for calorie calculations.
FTP Value|200|Enter user FTP Value - for more information visit: Peloton Power Zone Basics
Email|Blank|Enter an email address here to receive an automated email with end of ride stats and graphs attached.
Heart Rate Options| -|- 
→ Heart Rate service outside FTMS|Off|Heart Rate Service Outside FTMS: For iOS Users and Android Users using Android v9.0 or older, this setting enables the qDomyos App to create a new bluetooth service for the heart rate instead of adding it to FTMS. In short: If you are not using Android v10.0+ and you use qDomyos with zwift, leave it enabled, in all the other cases, disable it.
→ Disable HRM from Machinery|Off|Some machinery have an integrated HRM. Some of them are completely shit :D (Domyos treadmill for example). So this option, if enabled, will give you the opportunity to disable the reading and you can use an external one
→ HeartBelt Name|Disabled|Heart Belt Name: select your heart rate belt if you have one or leave it to disabled if you don’t have any. If your heart rate will not appear, just click the “REFRESH DEVICES LIST” button and wait 10-20 seconds and check again the combo list. <br />_**Note:**_ Apple Watch users should leave this setting disabled.
Use Miles unit in UI|Off|Toggle on to display distance in Miles, otherwise distance will be in Kilometers.
Pause when App Starts|Off|By default, QZ will start a ride as soon as the app is started and connected to the bike. Toggle on to start the app in paused mode, requiring the user to manually start a ride.
Continuous Moving|Off|This option is useful when you will do a Bootcamp workout: in this way the timer will keep counting even if your cadence is 0.

### Bike Options
|**Setting**|**Default Value**|**Description**|
|-----|-----|-----|
Speed calculates on Power|Off|Every bike calculates speed based on the cadence. If you want that the speed will be calculated based on your wattage (as zwift does) you need to turn on this setting.
Zwift Workout/Erg Mode|Off| ERG mode is an option activated by default in Zwift for workouts and intervalls(https://youtu.be/5KIY3sBvaVs). It's meant for "Smart-Bikes" as it does automatically adjust your resistance to match the target(Watts) in Zwift based on your cadence(rpm). If you leave it disable, the level of your resistance will never change. Leaving it off is a good way to start and validate how your bike behaves when you adjust the "Zwift Resistance Offset" and the "Zwift Resistance Gain". The sweet point is when the speed on a flat surface is similar in Zwift and on the qDomyos-Zwift apps. Once you enable ERG, you might consider setting the "Zwift Resistance Offset" to 0 as it should be adjusted automatically by the ERG.
Zwift Resistance Offset:|4|Zwift Resistance Offset: Forget about gears. You need to get yourself into the mindset of being on a Fixie (single geared bike). You’re best thinking of this setting as your fixed, single gear. It’s like the gear you feel comfortable spinning on a flat with. This will differ depending on your strength and fitness, so you’ll want to play about with it. <br />_**Note:** this setting is only applicable for bikes supporting electronically controlled resistance._
Zwift Resistance Gain:|1|Zwift Resistance Gain: This scales the resistance taken from your bike before reporting it to Zwift. Logically, the default is set to 1. But if you’re feeling a disconnect in speed between what you’re doing and what you’re seeing reflected on screen in Zwift then you may want to consider tweaking this. For example, a value of 1.25 will result in a 25% faster visual speed in Zwift, since this is determined by your resistance and cadence. It's worth mentioning this is technically “gaming” or cheating Zwift so you need to weigh up the importance you place on virtual simulation vs a real world simulation. <br />_**Note:** this setting is only applicable for bikes supporting electronically controlled resistance_
Zwift ERG Watt Up Filter:|0| When you're in ERG mode, zwift sends a target power request. If the power requested doesn't match the current power from your bike considering your current cadence and resistance level, the resistance changes to help you get closer to the target keeping your current cadence. If the filter is set to 0 watt, the resistance level will often adjusted to help you to get closer to the target in Zwift considering your current cadence. On the other end, if the filter is set to higher values, you will get less adjustment of the resistance and you will have to work more on your cadence to match that target in Zwift. These settings are the upper and lower margin before the adjustment of the resistance are attempted. Example : if the up and down filters are set to 10 and the goal is 100 Watts, a change of your resistance will only be attempted if your bike produces less than 90 Watts or more than 100 Watts.
Zwift ERG Watt Down Filter:|0|check the previous one
Resistance at Startup:|1|The resistance value that QZ will set at the startup of QZ

### Ant+ Options (Only for some Android)
|**Setting**|**Default Value**|**Description**|
|-----|-----|-----|
Ant+ Cadence|Off|?
Ant+ Heart|Off|?

### Tiles Options
* Each tile has two options, an 'order index' and a toggle. Order Index is simply the order in which the tiles appear on the screen numbered from 0, where 0 is the first tile.
* Remember to press OK on each tile option when making changes or else the changes won't be saved!

|**Setting**|**Default Value**|**Description**|
|-----|-----|-----|
Speed|On|Toggle on to display speed in “Miles per Hour” or “Kilometers per Hour”.
Inclination|On|(Treadmill Only) - Toggle on to display treadmill incline.
Cadence|On|(Bike Only) - Toggle on to display bike pedal cadence in rpm.
Elevation|On|(Treadmill Only) - Toggle on to display total elevation gain.
Calories|On|Calories - Toggle on to see estimated calories burned during session.
Odometer|On|Toggle on to see estimated distance traveled during session.
Pace|On|(Treadmill Only) - Toggle on to see current pace per km or mile.
Resistance|On|(Bike Only) - Toggle on to see resistance as broadcast by bike - for example value 1 - 32 for Echelon Brand Bikes.
Watt|On|Toggle on to see an instantaneous display of the amount of power you are producing in Watts; in other words a measure of how hard you are working.
Weight loss|On|?
AVG Watt|On|Toggle on to see the average power produced for the duration of the session.
FTP %|On|Toggle on to see an instantaneous display of the percentage of FTP and Power Zone (Z1 - Z7), refer to Power Zones.
Heart|On|Toggle on to see real time heart rate display from separate heart rate strap, compatible fitness device, or Apple Watch.
Fan|On|(Treadmill Only) - See and control built-in treadmill fan speed.
Joules|On|Toggle on to see the cumulate power produced during the session. 1 Watt = 1 Joule/Second .
Elapsed|On|Toggle on to see total time elapsed from beginning of session.
Moving Time|On|Toggle on to only count elapsed time when pedals are moving.
Peloton Offset|On|?
Lap Elapsed|On|?
Peloton Resistance|On|(Bike Only) - Toggle on to see resistance converted from bike brand resistance scale (i.e. Echelon 1-32) to Peloton resistance (1-100) so that riders can more easily follow instructors guidance.
Target Resistance|On|(Bike Only) - Toggle on to see target resistance for the bike as asked for by the training program.
Target Peloton Resistance|On|(Bike Only) - Toggle on to see target resistance for the bike as asked for by the training program based on Peloton resistance (1-100).
Target Cadence|On|(Bike Only) - Toggle on to see target cadence as asked for by the training program.
Target Power|On|(Bike Only) - Toggle on to see target power asked for by the training program.
Target Power Zone|On|(Bike Only) - Toggle on to see target power zone as asked for by the training program.
Watt/Kg|On|Toggle on to see the power to weight ratio.
Gears|On|(Bike Only) - ?
Time|On|Toggle on to see the current time.
Strokes Count|On|?
Strokes Length|On|?

### General UI Options
|**Setting**|**Default Value**|**Description**|
|-----|-----|-----|
| Top Bar Enabled | On | Toggle on to show the Bluetooth, Pause, Stop, and Lap buttons on top. |

### Heart Rate Zone Options
|**Setting**|**Default Value**|**Description**|
|----------|---------------|-------------| 
| Zone 1 % | 70            |             | 
| Zone 2 % | 80            |             | 
| Zone 3 % | 90            |             | 
| Zone 4 % | 100           |             | 

### Peloton Options
|**Setting**|**Default Value**|**Description**|
|------------------------------------------------|---------------|-------------| 
| Username                                       | username      |             | 
| Password                                       | *             |             | 
| Difficulty                                     | lower         |             | 
| PZP Username                                   | username      |             | 
| PZP Password                                   | *             |             | 
| Conversion Gain                                | 1             |             | 
| Conversion Offset                              | 0             |             | 
| Cycling Cadence Sensor (Peloton compatibility) | Off           |             | 
| Run Cadence Sensor (Peloton compatibility)     | Off           |             | 
| iOS Peloton Workaround                         | On            |             | 
| Override HR Metric:                            | Heart Rate    |             | 

### Training Program Options
|**Setting**|**Default Value**|**Description**|
|---------------------------------|---------------|-------------| 
| PID on Heart Zone               | Disabled      |             | 
| Training Program Random Options | Off           |             | 

### Domyos Treadmill Options
|**Setting**|**Default Value**|**Description**|
|---------------------------|---------------|-------------| 
| Speed/Inclination Buttons | Off           |             | 
| Distance on Console       | On            |             | 

### Inspire Bike Options
|**Setting**|**Default Value**|**Description**|
|--------------------------|---------------|-------------| 
| Advanced Peloton Formula | Off           |             | 

### Hammer Racer Bike Options
|**Setting**|**Default Value**|**Description**|
|----------------|---------------|-------------| 
| Enable Support | Off           |             | 

### Toorx/iConsole Options
|**Setting**|**Default Value**|**Description**|
|-----------------------------|---------------|-------------| 
| TRX ROUTE KEY Compatibility | Off           |             | 
| Toorx 3.0 Compatibility     | Off           |             | 
| Toorx/iConsole Bike         | Off           |             | 
| JLL IC400 Bike              | Off           |             | 

### Yesoul Bike Options
|**Setting**|**Default Value**|**Description**|
|----------------------------|---------------|-------------| 
| Yesoul New Peloton Formula | Off           |             | 

### Snode Bike Options
|**Setting**|**Default Value**|**Description**|
|------------|---------------|-------------| 
| Snode Bike | Off           |             | 

### Fitplus Bike Options
|**Setting**|**Default Value**|**Description**|
|---------------|---------------|-------------| 
| Fit Plus Bike | Off           |             | 

### Flywheel Bike Options
|**Setting**|**Default Value**|**Description**|
|----------------|---------------|-------------| 
| Samples Filter | 2             |             | 

### Domyos Bike Options
|**Setting**|**Default Value**|**Description**|
|----------------|---------------|-------------| 
| Cadence Filter | 0             |             | 

### Domyos Elliptical Options
|**Setting**|**Default Value**|**Description**| 
|-------------|---------------|-------------| 
| Speed Ratio | 1             |             | 

### Proform Bike Options
|**Setting**|**Default Value**|**Description**|
|-------------|---------------|-------------| 
| Wheel Ratio | 0.33          |             | 

### Fitshow Treadmill Options
|**Setting**|**Default Value**|**Description**|
|---------|---------------|-------------| 
| User ID | 7213994       |             | 

### M3i Bike Options
|**Setting**|**Default Value**|**Description**|
|--------------------------------|---------------|-------------| 
| Use QT search on Android / iOS | Off           |             | 
| Bike ID                        | 256           |             | 
| Speed Buffer Size              | 90            |             | 
| Use Kcal from the Bike         | On            |             | 

### Advanced Settings
|**Setting**|**Default Value**|**Description**|
|----------------------------|---------------|-------------| 
| Manual Device              | Disabled      |             | 
| Watt Offset (only < 0)     | 0             |             | 
| Watt Gain (max value 1.25) | 1             |             | 
| Speed Offset               | 0             |             | 
| Speed Gain                 | 1             |             | 
| Strava Suffix Activity     | ?             |             | 

### Cadence Sensor Options
|**Setting**|**Default Value**|**Description**|
|--------------------------|---------------|-------------| 
| Cadense Sensor as a Bike | Off           |             | 
| Cadence Sensor Options   | Disabled      |             | 
| Wheel Ratio              | 0.33          |             | 

### SmartSpin2k Options
|**Setting**|**Default Value**|**Description**|
|--------------------|---------------|-------------| 
| SmartSpin2k device | Disabled      |             | 

### Power from Heart Rate Options
|**Setting**|**Default Value**|**Description**|
|----------------|---------------|-------------| 
| Session 1 Watt | 200           |             | 
| Session 1 HR   | 150           |             | 
| Session 2 Watt | 230           |             | 
| Session 2 HR   | 170           |             | 


### Experimental Features
|**Setting**|**Default Value**|**Description**|
|-----------------------------------|---------------|-------------| 
| Relaxed Bluetooth for mad devices | Off           |             | 
| Simulate Battery Service          | Off           |             | 
| Virtual Device                    | On            |             | 
| Virtual Heart Only                | Off           |             | 
| Virtual Echelon                   | Off           |             | 
| Zwift Force Resistance            | Off           |             | 
| Bike Power Sensor                 | Off           |             | 
| Template Settings                 |               |             | 
| → qz (TcpClient)                    | Off           |             | 
| → vlc (TcpClient)                   | Off           |             | 
| → QZWS (WebServer)                  | Off           |             | 
| Android WakeLock                  | On            |             | 
| Debug Log                         | Off           |             | 
