# Advanced Config Options

This section covers more advanced settings that can be used to define more complex wind behavior. 

CPWE will **always prefer the more advanced settings.** For instance: if you have both the key(s) and the floatcurve intended to replace it/them in a given Wind or Flowmap node, CPWE will ignore the keys and use the floatcurve instead.  
NOTE: For all multiplier curves, if no curve is inputted, a default value of 1 is used.  The exception to these are the AltitudeSpeedMultiplierCurve and RadiusSpeedMultiplierCurve, which implement fade-out behavior towards the edge of the specified min/max altitudes and radius, respectively.  

Some Terminology to clarify before going in:
- Domain = the set of X values that can be inputted
- Range = the set of Y values that can be outputted
- Clamp = restrict a value to a certain minimum and maximum value.

## Fade Behavior  
When using the minAlt and maxAlt keys, default fade behavior is set up so that the wind pattern or flowmap will fade in/out at the upper and lower 10% of the pattern or the upper and lower 1000m (1km), whichever is lower. However, that may not be ideal for some applications, and greater control over fade behavior may be desired.  
**NOTE:** Even though only the wind node is shown in the examples, these settings can also be applied to Flowmaps.

### AltitudeRange
Both Wind objects and Flowmaps can take in an `AltitudeRange {}` node which provides start and end points for fade behavior. 

```
Wind
{
    AltitudeRange
    {
        startStart = (The lowest altitude where the wind object or flowmap will take effect)
        startEnd = (The lowest altitude where the wind object or flowmap is at 100% of its base speed)
        endStart = (The highest altitude where the wind object or flowmap is at 100% of its base speed)
        endEnd = (The highest altitude where the wind object or flowmap will take effect)
    }
}
```
Between startStart and startEnd, and endStart and endEnd, the wind object or flowmap's speed will be linearly interpolated between 0% and 100% of the base speed. This setting will be most useful if you plan to stack flowmaps on top of each other for different wind patterns at different altitude ranges.  
Note: If any keys are missing from an `AltitudeRange {}` node, default values and fade behavior from the minAlt and maxAlt keys will be used instead.

### AltitudeSpeedMultiplierCurve  
If even more control over wind fades is desired, or if you want the wind speed to go over 100% of the base speed, then you may elect to use an `AltitudeSpeedMultiplierCurve {}` floatcurve, which fits in as shown here:
```
Wind
{
    AltitudeSpeedMultiplierCurve
    {
        //Adds a multiplier to the wind speed based on altitude. 
        //For Wind objects, this multiplier can go negative.
        //For Flowmaps, this multiplier cannot go below zero
        //    (i.e. if a multiplier less than zero is outputted, it is instead set to zero).
    }
}
```
**NOTE:** If you have both an `AltitudeRange {}` node and an `AltitudeSpeedMultiplierCurve {}` in a given Wind or Flowmap node, **only the multiplier curve will be read.**

## Advanced Wind Node Settings

(IMPORTANT: Some floatcurves can only be used by certain wind pattern types. All the wind patterns that a given floatcurve can be applied to are listed under each floatcurve)  
Wind nodes can use the following floatcurves:
```
Wind
{
    AltitudeSpeedMultiplierCurve
    {
        //Used by all wind patterns to add a multiplier to the wind speed based on altitude. 
        //Used in place of the "minAlt" and "maxAlt" keys.
        //Both Domain and Range are not clamped. 
    }
    RadiusCurve
    {
        //Used by JetStream and PolarStream to set the radius (1/2 the width) of the 
        //    current as a function of longitude and latitude, respectively.
        //Used in place of the "radius" key.
        //Domain is clamped to [-180, 180] for Jetstream and [-90, 90] for PolarStream.
        //Range has a minimum of 0.
    }
    LatitudeCurve
    {
        //Used exclusively by the Jetstream pattern to define its Latitude as a function of Longitude.
        //Used in place of the "latitude" key.
        //Domain is clamped to [-180, 180].
        //Range is clamped to [-90, 90].
    }
    LongitudeCurve
    {
        //Used exclusively by the Polarstream pattern to define its Longitude as a function of Latitude.
        //Used in place of the "longitude" key.
        //Domain is clamped to [-90, 90].
        //Range is clamped to [-180, 180].
    }
    LonLatSpeedMultiplierCurve
    {
        //Used by JetStream and PolarStream to add a multiplier to the wind speed based on 
        //    longitude or latitude, respectively.
        //Domain is clamped to [-180, 180] for Jetstream and [-90, 90] for PolarStream.
        //Range is not clamped and can go negative if desired.
    }
    RadiusSpeedMultiplierCurve
    {
        //Used by all wind patterns to add a wind speed multiplier based on the 
        //    fraction of the distance to the center of the current
        //Domain is clamped to [0,1].
        //Range is not clamped and can go negative if desired.
    }
}
```

## Advanced Flowmap Node Settings

Flowmap nodes have the following set of advanced settings:
```
Flowmap
{
    //The different axes of a flowmap can have separate base speeds using any or all of the following keys:
    eastWestWindSpeed = (wind speed in m/s in the east/west direction, or red channel)
    northSouthWindSpeed = (wind speed in m/s in the north/south direction, or green channel)
    verticalWindSpeed = (wind speed in m/s in the up/down direction, or blue channel)

    //The following FloatCurves can be applied to a flowmap:
    AltitudeSpeedMultiplierCurve
    {
        //Adds a multiplier to the wind speed based on altitude. 
        //used in place of the "minAlt" and "maxAlt" keys
        //Domain is not clamped.
        //Range has a minimum of 0.
    }
    EastWestAltitudeSpeedMultiplierCurve
    { 
        //Adds an additional multiplier to the east/west (red) wind component based on altitude.
        //Range is not clamped and can go negative if desired.
    }
    NorthSouthAltitudeSpeedMultiplierCurve
    { 
        //Adds an additional multiplier to the north/south (green) wind component based on altitude.
        //Range is not clamped and can go negative if desired.
    }
    VerticalAltitudeSpeedMultiplierCurve
    { 
        //Adds an additional multiplier to the vertical (blue) wind component based on altitude.
        //Range is not clamped and can go negative if desired.
    }
}
```