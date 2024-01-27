# Advanced Config Options

For more advanced wind behavior, you can use floatcurves to define some aspects of the wind in place of some of the regular keys.

### Wind Nodes

Wind nodes can use the following float curves:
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
        //Used by the Jetstream pattern to define its Latitude as a function of Longitude.
        //used in place of the "latitude" key
    }
    LongitudeCurve
    {
        //Used by the Polarstream pattern to define its Longitude as a function of Latitude.
        //used in place of the "longitude" key
    }
}
```

### Flowmap Nodes

Flowmap nodes can use the following floatcurves:
```
Flowmap
{
    AltitudeSpeedMultiplierCurve
    {
        //Add a multiplier to the wind speed based on altitude. 
        //Intended use is to scale it from 0 to 1, but there is no theoretical limit.
        //used in place of the "minAlt" and "maxAlt" keys
    }
}
```