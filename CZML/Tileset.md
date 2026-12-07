This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# Tileset

A 3D Tiles tileset.

**Interpolatable**: no

## Properties

**show** - [[Boolean]]

Whether or not the tileset will be shown.

Default: `true`


**uri** - [[Uri]] - **Required**

The URI of a 3D Tiles tileset. For broadest compatibility, the URI should be accessible through Cross-Origin Resource Sharing (CORS).


**maximumScreenSpaceError** - [[Double]]

The maximum screen space error used to drive level of detail refinement.


