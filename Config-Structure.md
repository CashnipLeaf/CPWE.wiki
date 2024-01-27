## Basic Config Structure
This page covers the basics for writing configs for CPWE. 
For this example, we will write a config for Kerbin, but you can interchange this with any body. 

An important note: Wind vectors in CPWE are additive. That is to say, if you have an updraft of 20m/s overlapping with an updraft of 10m/s, the overlapping region will experience a combined 30m/s updraft.

Every CPWE config starts with a top level node called `CPWE`
```
CPWE
{

}
```
From there, we add bodies using subnodes titled `CPWE_BODY`. This node must contain a `body` key which references the *internal* name of the body. 
Obviously, for Kerbin, this is simply "Kerbin".  
Note: Under a given `CPWE` node, you may add any number of `CPWE_BODY` nodes as long as they refer to different bodies.
```
CPWE
{
    CPWE_BODY
    {
        body = Kerbin
    }
    //Duna included for the sake of example, will be omitted in future examples
    CPWE_BODY
    {
        body = Duna
    }
}
```
Next, we add wind objects. These fall into two categories: Wind and Flowmap. Wind objects are basic and very flexible, but Flowmaps can define prevailing winds for an entire body in one fell swoop. For a given body, we enter them as such:
```
CPWE
{
    CPWE_BODY
    {
        body = Kerbin

        Wind
        {

        }

        Flowmap
        {

        }
    }
}
```
Note: you may add as many or as few of these as you would like. 

### Wind Nodes
There are five wind objects you can define using a Wind node: Jetstream, Polarstream, Updraft, Vortex, and Converging:
- Jetstream defines wind in an east/west direction
- Polarstream defines wind in a north/south direction
- Updraft defines wind in the vertical direction
- Vortex defines wind in a circular pattern
- Converging defines wind that converges to a point. 

Important note: all wind objects are defined using a Wind node. based on what patternType is inputted, CPWE will read different values.
All wind objects have a common set of keys to input, and some have keys that are specific to a given pattern type. Some keys will also result in different behavior for different wind objects. 
Keys with identical behavior across all wind patterns are as follows:
```
Wind
{
    patternType = (Jetstream, Polarstream, Updraft, Vortex, or Converging)
    windSpeed = (wind speed in m/s.)
        - for Jetstream, a positive wind speed results in west-to-east wind flows.
        - for Polarstream, a positive wind speed results in south-to-north wind flows.
        - for Updraft, a positive wind speed results in an upwards wind flow.
        - for Vortex, a positive wind speed results in a clockwise wind flow around the center, 
              assuming the surface of the body is the clock face.
        - for Converging, a positive wind speed results in wind flows pointing towards the center.
    minAlt = (minimum altitude this flowmap will apply to, in meters. default is zero, or sea level)
    maxAlt = (maximum altitude this flowmap will apply to, in meters. default is infinity)
    radius = (the radius or half the width of the pattern in degrees of longitude)
}
```
Jetstream and Polarstream have specific behavior with the following keys:
```
Wind
{
    longitude = (for Jetstream, this defines the longitude that the stream starts at. ignored by Polarstream)
    latitude = (for Polarstream, this defines the latitude that the stream starts at. ignored by Jetstream)
    length = (the length of the stream in degrees of longitude/latitude.)
        - A positive length value means the pattern extends west-to-east for Jetstream, 
            and south-to-north for Polarstream. 
        - A negative length value reverses this direction.
}
```
The following keys have the same behavior for Vortex, Updraft, and Converging wind patterns:
```
Wind
{
    longitude = (the longitude of the center of the wind pattern)
    latitude = (the latitude of the center of the wind pattern)
}
```
For more advanced wind behavior, you can use floatcurves to define some aspects of the wind in place of some of the regular keys:
```
Wind
{
    AltitudeSpeedMultiplierCurve
    {
        //Add a multiplier to the wind speed based on altitude. Intended use is to scale it from 0 to 1, but there is no theoretical limit.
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
Flowmaps define prevailing winds for an entire body in one single file. If desired, multiple of them can be used to define prevailing winds at different altitudes. 
A Flowmap is encoded as a texture with the Red (R) channel representing East/West, the Green (G) channel representing North/South, and the Blue (B) channel representing Up/Down. An important thing to note is that a flowmap reads a value on a range of [-1,1], while the color on a flowmap has a range of [0,1]. Thus, a color of `0.5`, or 127 on the color range [0,255] represents a neutral (or zero) wind speed for that direction. 
- On the Red (R) channel, a positive value represents a west-to-east wind flow, while negative represents east-to-west.
- On the Green (G) channel, a positive value represents a south-to-north wind flow, while a negative value represents north-to-south.
- On the Blue (B) channel, a positive value represents an upwards wind flow, while a negative value represents a downwards wind flow.

The Flowmap node goes as follows:
```
Flowmap
{
    windSpeed = (base wind speed in m/s)
    minAlt = (minimum altitude this flowmap will apply to, in meters. default is zero, or sea level)
    maxAlt = (maximum altitude this flowmap will apply to, in meters. default is infinity)
    useThirdChannel = (true/false. if set to true, CPWE will read the flowmap's blue channel. default is false)
    VerticalWindMultiplier = (multiplier for the vertical wind component. default is 1.0)
    map = (file path to your texture, starting inside the GameData folder. e.g. "CPWE_configs/my_flowmap.png")
        - I recommend using a flowmap that has a 2:1 aspect ratio (i.e. 1024x512 pixels)
}
```
NOTE: The windSpeed key defines the maximum wind speed for *each component.* Therefore, it is possible to have a local wind speed higher than the base speed depending on the values in the flowmap.

For more advanced wind behavior, you can use floatcurves to define some aspects of the wind:
```
Flowmap
{
    AltitudeSpeedMultiplierCurve
    {
         //Add a multiplier to the wind speed based on altitude. Intended use is to scale it from 0 to 1, but there is no theoretical limit.
    }
}
```

## Bringing it all together

The example shown below includes a Vortex placed on top of the KSC and a Flowmap for Kerbin that defines wind flows from sea level to 10km in altitude.
```
CPWE
{
    CPWE_BODY
    {
        body = Kerbin

        Wind
        {
            patternType = Vortex
            windSpeed = 15
            longitude = -74
            latitude = 0
            radius = 2
            maxAlt = 9000
        }

        Flowmap
        {
            windSpeed = 15
            maxAlt = 10000
            useThirdChannel = false
            map = ExampleConfigs/kerbin_highaltitude_flowmap.png
        }
    }
}
```