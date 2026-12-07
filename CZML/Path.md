This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# Path

A polyline defined by an object's motion over time. Its vertices are sampled from the object's `position`. A path must be constrained in time either by the object's `availability` or by both `leadTime` and `trailTime`.

**Interpolatable**: no

## Properties

**show** - [[Boolean]]

Whether or not the path will be shown.

Default: `true`


**leadTime** - [[Double]]

The time ahead of the animation time, in seconds, to show the path. The time will be limited to not exceed the object's availability. By default, the value is unlimited, which effectively results in drawing the entire available path of the object.


**trailTime** - [[Double]]

The time behind the animation time, in seconds, to show the path. The time will be limited to not exceed the object's availability. By default, the value is unlimited, which effectively results in drawing the entire available path of the object.


**width** - [[Double]]

The width of the path line.

Default: `1.0`


**resolution** - [[Double]]

The maximum step-size, in seconds, used to sample the path. If the `position` property has data points farther apart than resolution specifies, additional samples will be computed, creating a smoother path.

Default: `60.0`


**material** - [[PolylineMaterial]]

The appearance of the path.

Default: `solid white`


**materialMode** - [[PathMode]]

Whether the material applies to the whole path or portions of the path.

Default: `WHOLE`


**distanceDisplayCondition** - [[DistanceDisplayCondition]]

The display condition specifying at what distance from the camera this path will be displayed.


**relativeTo** - [[String]]

If specified, indicates that the path should be drawn in a different reference frame. If the value is "FIXED" or "INERTIAL", the path will be drawn in that frame. Otherwise, the value is the ID of an object and the path will be drawn relative to that object.


