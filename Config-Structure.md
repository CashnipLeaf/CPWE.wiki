# Basic Config Structure
(IMPORTANT: This page is incomplete. I will finish it before the beta release.)  
This page covers the basics for writing configs for CPWE. 
For this example, we will write a config for Kerbin, but you can interchange this with any body. 

Every CPWE config starts with a top level node called "CPWE"
```
CPWE
{

}
```
From there, we add bodies with subnodes titled "CPWE_BODY". This node must contain a "body" key which references the *internal* name of the body. 
Obviously, for Kerbin, this is simply "Kerbin".
```
CPWE
{
    CPWE_BODY
    {
        body = Kerbin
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

### Flowmap Nodes
Flowmaps define prevailing winds for an entire body in one single file. If desired, multiple of them can be used to define prevailing winds at different altitudes. 
A Flowmap is encoded as a texture with the Red (R) channel representing East/West, the Green (G) channel representing North/South, and the Blue (B) channel representing Up/Down. An important thing to note is that a flowmap reads a value on a range of [-1,1], while the color on a flowmap has a range of [0,1]. Thus, a color of `0.5`, or 127 on the color range [0,255] represents a neutral wind speed for that direction. 
- On the Red (R) channel, a positive value represents a west-to-east wind flow, while negative represents east-to-west.
- On the Green (G) channel, a positive value represents a south-to-north wind flow, while a negative value represents north-to-south.
- On the Blue (B) channel, a positive value represents an upwards wind flow, while a negative value represents a downwards wind flow.

The Flowmap node goes as follows:
```
Flowmap
{
    windSpeed = (base wind speed in m/s)
    minAlt = (minimum altitude this flowmap will apply to, in meters. If omitted, default is zero, or sea level)
    maxAlt = (maximum altitude this flowmap will apply to, in meters. If omitted, default is infinity)
    useThirdChannel = (true/false. if set to true, CPWE will read the flowmap's blue channel. default is false)
    map = (file path to your texture, starting inside the GameData folder. e.g. "CPWE_configs/my_flowmap.png")
}
```