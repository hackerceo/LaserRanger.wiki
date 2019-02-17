# LaserRanger Library
### (A functional work in progress)

### CURRENT TODOs:
1. Create abstract LaserRanger class and have it called with an implementation (following [NeoPixelBus](https://github.com/Makuna/NeoPixelBus) design).  This will allow multiple implementations for various kinds of laser rangefinder modules as they come to market and/or are hacked out of commercial products.
2. Finish ODC implementation to handle and save error number when distance measurement fails.
3. Get more modules to confirm compatability with more that just [this laser module](https://www.aliexpress.com/store/product/New/620655_32794464372.html)
***

## LaserRanger-ODC Module

**_Including the library and define the LaserRanger object_**
```
#include <LaserRanger.h>
.
.
.
LaserRangerODC laserObject(13, 12); // [Rx pin, Tx pin]
``` 


**_Turn laser pointer dot on/off_**

_In Hi-AT Laser Rangefinder modules the laser pointer dot automatically turns off after measurement attemp. There is logic that automatically turns on the laser pointer after measurment. It takes several seconds after measurement for the laser pointer dot to turn back on using because of the way in which the module operates_
```
laserObject.laserPointerOn();  
laserObject.laserPointerOff();
```


**_Take a distance measurement using a "fastest answer" method_**
```
laserObject.findDistanceFast();
```


**_Take a distance measurement using a "most accurate answer" method_**
```
laserObject.findDistanceExact();
```  


**_Take a distance measurement using the module's default accuracy vs. speed method_**
```
laserObject.findDistance();
```  


**_Polling function used to wait for measurement to complete_**

_Function will return true when measurement has completed, otherwise returns false_
```
void setup() {
  Serial.begin(9600);
  laserObject.findDistance();
}

void loop() {
  if (laserObject.doProcess() == true) {  
    int measurementInMM = laserObject.getMeasureDistance();
    Serial.print("Distance is: ");
    Serial.println(measurementInMM);
  }
}
```

**_Get the results of the last successful measurement_**

 _(for the moment, this function currently returns the distance in millimeters)_

```
long measurementInMM = laserObject.getMeasureDistance();
``` 


**_Get the signal variance of the last successful measurement_**

 _(This is not clearly defined in the laser module documentation)_

```
int measurementVariance = laserObject.getMeasureVariance();
```


**_Get the error number that occured during the last measurement attemp_**

 _(This is not yet implemented)_

```
int lastError = laserObject.getMeasureError();
```

