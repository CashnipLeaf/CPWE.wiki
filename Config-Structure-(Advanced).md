# Advanced Config Options

This section covers more advanced settings that can be used to define more complex wind behavior. 

NOTE: CPWE will **always prefer the more advanced settings.** For instance: if you have both the key(s) and the floatcurve intended to replace it/them in a given Wind or Flowmap node, CPWE will ignore the keys and use the floatcurve instead.

### Wind Nodes

(IMPORTANT: Some floatcurves can only be used by certain wind pattern types. All the wind patterns that a given floatcurve can be applied to are listed under each floatcurve)  
Wind nodes can use the following floatcurves:
```
Wind
{
    AltitudeSpeedMultiplierCurve
    {
        //Add a multiplier to the wind speed based on altitude. 
        //Intended use is to scale it from 0 to 1, but there is no theoretical limit.
        //used in place of the "minAlt" and "maxAlt" keys
        //All wind pattern types can use this
    }
    LatitudeCurve
    {
        //Used exclusively by the Jetstream pattern to define its Latitude as a function of Longitude.
        //used in place of the "latitude" key
    }
    LongitudeCurve
    {
        //Used exclusively by the Polarstream pattern to define its Longitude as a function of Latitude.
        //used in place of the "longitude" key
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

    AltitudeSpeedMultiplierCurve
    {
        //A floatcurve to a multiplier to the wind speed based on altitude. 
        //Intended use is to scale it from 0 to 1, but there is no theoretical limit.
        //used in place of the "minAlt" and "maxAlt" keys
    }
}
```