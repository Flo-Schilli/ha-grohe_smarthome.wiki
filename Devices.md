## Grohe Sense
### Sensors
 - **Temperature**
 - **Humidity**
 - **Latest notification**

### Diagnostic Sensors
 - **Battery**

### Notes
It's a small, battery-powered device, so don't expect frequent updates. 
It seems to measure every hour, but Grohe says it only uploads every 24 hours. 
The implemented sensors only give the latest measurement returned from the server.

***

## Grohe Sense Guard 
### Sensors
 - **Consumption today** (as total increasing)
 - **Total water consumption**
 - **Actual flow rate**
 - **Actual pressure** 
 - **Average daily consumption**
 - **Average monthly consumption**
 - **Latest consumption**
 - **Latest max flow rate**
 - **Temperature**
 - **Latest notification**

### Diagnostic Sensors:
 - **Online**
 - **Update available**
 - **Wifi quality**

### Additional Entities:
 - **Valve**

### Notes
The Sense Guard uploads data to its server every 15 minutes (according to experience), so don't expect to use this for anything close to real-time. 
For water withdrawals, it seems to report the withdrawal only when it ends, so if you continuously withdraw water, those sensors may stay at 0.
Hopefully, that would show up in the flow_rate sensor.

***

## Grohe Blue Home/Professional

### Sensors
- **Cycles carbonated**
- **Cycles still**
- **Date cleaning**
- **Date CO2 replacement**
- **Date Filter replacement**
- **Time idle (max)**
- **Time operating**
- **Time pump running**
- **Time since last withdrawal**
- **Water running carbonated**
- **Water running medium**
- **Water running still**
- **Remaining CO2**
- **Remaining Filter**
- **Remaining CO2 total**
- **Remaining Filter total**
- **Filter type**
- **Latest notification**

### Controls
- **Notifications**

### Diagnostic Sensors
- **Count cleaning**
- **Count filter change**
- **Count Power cut**
- **Count pump**
- **Time since restart**
- **Time offset**
- **Update available**
- **Online**