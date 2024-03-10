This page covers more advanced settings that can be used to define more complex wind behavior. 

CPWE will **always prefer the more advanced settings.** For instance: if you have both the key(s) and the floatcurve intended to replace it/them in a given Wind or Flowmap node, CPWE will ignore the keys and use the floatcurve instead.  

Some Terminology to clarify before going in:
- Domain = the set of X values that can be inputted
- Range = the set of Y values that can be outputted
- Clamp = restrict a value to a certain minimum and maximum value.

## Altitude-based Fade Behavior  
When using the minAlt and maxAlt keys, default fade behavior is set up so that the wind pattern or flowmap will fade in/out at the upper and lower 10% of the pattern or the upper and lower 1000m (1km), whichever is lower. However, that may not be ideal for some applications, and greater control over fade behavior may be desired.  
**NOTE:** Even though only the wind node is shown in the examples below, these settings can also be applied to Flowmaps.

### AltitudeRange
Both Wind objects and Flowmaps can take in an `AltitudeRange {}` node which provides start and end points for fade behavior. 

```
Wind
{
    AltitudeRange
    {
        startStart = (The lowest altitude where the wind object or flowmap will take effect)
        startEnd = (The lowest altitude where the wind object or flowmap will be at 100% of its base speed)
        endStart = (The highest altitude where the wind object or flowmap will be at 100% of its base speed)
        endEnd = (The highest altitude where the wind object or flowmap will take effect)
    }
}
```
Between startStart and startEnd, and endStart and endEnd, the wind object or flowmap's speed will be linearly interpolated between 0% and 100% of the base speed. This setting will be most useful if you plan to stack flowmaps on top of each other for different wind patterns at different altitude ranges.  
Note: If any keys are missing from an `AltitudeRange {}` node, the default values and fade behavior from the minAlt and maxAlt keys will be used instead.

### AltitudeSpeedMultiplierCurve  
If even greater control over altitude fading is desired, or if you want the wind speed to go over 100% of the base speed at any point, then you may elect to use an `AltitudeSpeedMultiplierCurve {}` floatcurve instead of the `AltitudeRange {}` node, which fits in as shown here:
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
If you want the wind speed to be fully faded out, the multiplier should return zero. It is up to you to ensure that your floatcurve does this properly.

**NOTE:** If you have both an `AltitudeRange {}` node and an `AltitudeSpeedMultiplierCurve {}` in a given Wind or Flowmap node, **only the multiplier curve will be read.**

## Advanced Wind Node Settings

**IMPORTANT:** Most of these settings can only be used by certain wind pattern types. All the wind patterns that a given setting can be applied to are listed under each setting.  
Wind nodes can take in the following advanced settings:
```
Wind
{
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
        //If this curve is not inputted, it is assumed to return 1 at all input values.
    }
    RadiusSpeedMultiplierCurve
    {
        //Used by all wind patterns to add a wind speed multiplier based on the 
        //    fraction of the distance to the center of the current.
        //Domain is clamped to [0,1].
        //Range is not clamped and can go negative if desired.
        //If this curve is not inputted, 
        //    a default curve will be created that fades out at the outer 20% of the curve.
    }
}
```

## Advanced Flowmap Node Settings

Flowmaps can have different base speeds set on all three axes. In addition, each of the three axes can also take in an additional wind speed multiplier vs altitude curve, which gets added on top of the fade behavior settings mentioned above. Also, these multiplier curves are not clamped and can go negative if desired. 
```
Flowmap
{
    //The following keys set the wind speed for each axis. 
    //In the event that one or more of these keys are not entered, 
    //    the value from the default windSpeed key will be used instead.

    eastWestWindSpeed = (wind speed in m/s in the east/west direction, or red channel)
    northSouthWindSpeed = (wind speed in m/s in the north/south direction, or green channel)
    verticalWindSpeed = (wind speed in m/s in the up/down direction, or blue channel)

    //Additional Wind Speed Multiplier vs Altitude curves for each axis
    //If the given curve is not inputted, it is assumed to return 1 at all altitudes.
    EastWestAltitudeSpeedMultiplierCurve
    { 
        //Adds an additional multiplier to the east/west (red) wind component based on altitude.
    }
    NorthSouthAltitudeSpeedMultiplierCurve
    { 
        //Adds an additional multiplier to the north/south (green) wind component based on altitude.
    }
    VerticalAltitudeSpeedMultiplierCurve
    { 
        //Adds an additional multiplier to the vertical (blue) wind component based on altitude.
    }
}
```

## Dynamic Wind Node Settings  
These next few options allow you to make the winds more dynamic by having them change over time.  
**IMPORTANT NOTES:** 
- All time-based floatcurves will loop over once the end is reached. The end is determined by the highest time value you input.
- Time is measured in seconds since the start of the save (Year 1, Day 1, 0h, 0m, 0s).
```
Wind
{
    TimeSettings //controls fade-in and fade-out
    {
        interval = //the total duration of the time interval
        duration = //the duration that the wind lasts within the time interval, starting at the beginning of the interval
        fadeIn = //the time it takes for the wind begins to fade in from 0 at the beginning of its duration
        fadeOut = //the time it takes for the wind to fade out to 0 at the end of its duration
        offset = //how much to offset the beginning of the interval by
    }

    TimeSpeedMultiplierCurve
    {
        //Adds a multiplier to the wind speed based on the time. 
        //All wind objects can use this curve
        //NOTE: this will override the TimeSettings node.
    }
    LongitudeTimeCurve
    {
        //Sets the longitude of the center of the pattern based on time. 
        //Only Vortex, Updraft, and Converging patterns can utilize this curve.
    }
    LatitudeTimeCurve
    {
        //Sets the latitude of the center of the pattern based on time. 
        //Only Vortex, Updraft, and Converging patterns can utilize this curve.
    }
}
```
```
Flowmap
{
    TimeSettings //controls fade-in and fade-out
    {
        interval = //the total duration of the time interval
        duration = //the duration that the wind lasts within the time interval, starting at the beginning of the interval
        fadeIn = //the time it takes for the wind begins to fade in from 0 at the beginning of its duration
        fadeOut = //the time it takes for the wind to fade out to 0 at the end of its duration
        offset = //how much to offset the beginning of the interval by
    }

    TimeSpeedMultiplierCurve
    {
        //Adds a multiplier to the wind speed based on the time.
        //This multiplier is applied to all three components of the wind speed
        //NOTE: this will override the TimeSettings node.
    }
}
```