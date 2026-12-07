This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# Fan

A fan originating at an object's position, defined by a list of outward `directions` and a radial extent.

_Note: This type is an extension and may not be implemented by all CZML clients._

**Interpolatable**: no

## Properties

**show** - [[Boolean]]

Whether or not the fan will be shown.

Default: `true`


**directions** - [[DirectionList]] - **Required**

The list of outward directions defining the fan.


**radius** - [[Double]]

The radial extent of the fan. Required when `perDirectionRadius` is false.


**perDirectionRadius** - [[Boolean]]

Whether the magnitude of each direction defines the radial extent, instead of `radius`.

Default: `false`


**material** - [[Material]]

The appearance of the fan's surface.

Default: `solid white`


**fill** - [[Boolean]]

Whether or not the fan's surface will be shown.

Default: `true`


**outline** - [[Boolean]]

Whether or not the fan's outline will be shown.

Default: `false`


**outlineColor** - [[Color]]

The color of the fan's outline.

Default: `black`


**outlineWidth** - [[Double]]

The width of the fan's outline.

Default: `1.0`


**numberOfRings** - [[Integer]]

The number of outline rings to draw, starting from the outer edge and equidistantly spaced towards the center.

Default: `6`


