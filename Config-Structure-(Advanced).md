# Advanced Config Options

This section covers more advanced settings that can be used to define more complex wind behavior. 

CPWE will **always prefer the more advanced settings.** For instance: if you have both the key(s) and the floatcurve intended to replace it/them in a given Wind or Flowmap node, CPWE will ignore the keys and use the floatcurve instead.  
NOTE: For all multiplier curves, if no curve is inputted, a default value of 1 is used.  The exception to these are the AltitudeSpeedMultiplierCurve and RadiusSpeedMultiplierCurve, which implement fade-out behavior towards the edge of the specified min/max altitudes and radius, respectively.  

Some Terminology to clarify before going in:
- Domain = the set of X values that can be inputted
- Range = the set of Y values that can be outputted
- Clamp = restrict a value to a certain minimum and maximum value.

### Wind Nodes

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

### Flowmap Nodes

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