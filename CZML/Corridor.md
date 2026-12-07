This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# Corridor

A region surrounding a sequence of positions, with a specified width, that follows an ellipsoid's curvature, lies on its surface or at a specified height, or is extruded to another height to form a volume.

**Interpolatable**: no

## Properties

**show** - [[Boolean]]

Whether or not the corridor will be shown.

Default: `true`


**positions** - [[PositionList]] - **Required**

The array of positions defining the centerline of the corridor.


**width** - [[Double]] - **Required**

The width of the corridor, which is the distance between the edges of the corridor.


**height** - [[Double]]

The height of the corridor relative to the reference surface.

Default: `0.0`


**heightReference** - [[HeightReference]]

The height reference of the corridor, which indicates if `height` is relative to terrain or not.

Default: `NONE`


**extrudedHeight** - [[Double]]

The height of the corridor's extruded face relative to the reference surface.


**extrudedHeightReference** - [[HeightReference]]

The extruded height reference of the corridor, which indicates if `extrudedHeight` is relative to terrain or not.

Default: `NONE`


**cornerType** - [[CornerType]]

The style of the corners of the corridor.

Default: `ROUNDED`


**granularity** - [[Double]]

The sampling distance, in radians.

Default: `π / 180.0`


**fill** - [[Boolean]]

Whether or not the corridor's surfaces will be shown.

Default: `true`


**material** - [[Material]]

The appearance of the corridor's surfaces.

Default: `solid white`


**outline** - [[Boolean]]

Whether or not the corridor's outline will be shown.

Default: `false`


**outlineColor** - [[Color]]

The color of the corridor outline.

Default: `black`


**outlineWidth** - [[Double]]

The width of the corridor outline.

Default: `1.0`


**shadows** - [[ShadowMode]]

Whether or not the corridor casts or receives shadows.

Default: `DISABLED`


**distanceDisplayCondition** - [[DistanceDisplayCondition]]

The display condition specifying the distance from the camera at which this corridor will be displayed.


**classificationType** - [[ClassificationType]]

Whether a classification affects terrain, 3D Tiles, or both.

Default: `BOTH`


**zIndex** - [[Integer]]

The z-index of the corridor, used for ordering ground geometry. Only has an effect if the corridor is constant, and `height` and `extrudedHeight` are not specified.

Default: `0`


