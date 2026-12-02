This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# Vector

A graphical vector originating at an object's `position` and extending in a specified direction for a specified length.

_Note: This type is an extension and may not be implemented by all CZML clients._

**Interpolatable**: no

## Properties

**show** - [[Boolean]]

Whether or not the vector will be shown.

Default: `true`


**color** - [[Color]]

The color of the vector.

Default: `white`


**direction** - [[Direction]] - **Required**

The direction in which the vector points.


**length** - [[Double]]

The length of the vector, in meters.

Default: `1.0`


**minimumLengthInPixels** - [[Double]]

The minimum displayed length of the vector, in pixels.

Default: `0.0`


