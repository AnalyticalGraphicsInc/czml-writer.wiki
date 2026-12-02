This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# ConicSensor

A conical sensor volume originating at an object's position, defined by inner and outer half-angles, clock angles, and radial limits.

_Note: This type is an extension and may not be implemented by all CZML clients._

**Interpolatable**: no

## Properties

**show** - [[Boolean]]

Whether or not the entire sensor volume will be shown.

Default: `true`


**innerHalfAngle** - [[Double]]

The half-angle, in radians, of the inner conical boundary.

Default: `0.0`


**outerHalfAngle** - [[Double]]

The half-angle, in radians, of the outer conical boundary.

Default: `π`


**minimumClockAngle** - [[Double]]

The minimum azimuthal clock angle, in radians, about the sensor's principal axis.

Default: `0.0`


**maximumClockAngle** - [[Double]]

The maximum azimuthal clock angle, in radians, about the sensor's principal axis.

Default: `2π`


**minimumRadius** - [[Double]]

The minimum radial extent of the sensor volume, in meters from its origin.

Default: `0.0`


**maximumRadius** - [[Double]]

The maximum radial extent of the sensor volume, in meters from its origin.

Default: `Infinity`


**radius** - [[Double]]

The maximum radial extent of the sensor volume, in meters from its origin. Prefer `maximumRadius` instead.

Default: `Infinity`


**showIntersection** - [[Boolean]]

Whether or not the intersection of the sensor volume with the ellipsoid will be shown.

Default: `true`


**intersectionColor** - [[Color]]

The color of the line representing the intersection of the sensor volume with the ellipsoid.

Default: `white`


**intersectionWidth** - [[Double]]

The width, in pixels, of the line representing the intersection of the sensor volume with the ellipsoid.

Default: `1.0`


**showLateralSurfaces** - [[Boolean]]

Whether or not the lateral surfaces, i.e., the outer sides of the sensor volume, are shown.

Default: `true`


**lateralSurfaceMaterial** - [[Material]]

The appearance of the sensor volume's lateral surfaces, i.e., its outer sides.

Default: `solid white`


**showEllipsoidSurfaces** - [[Boolean]]

Whether or not the portion of the ellipsoid within the sensor volume will be shown.

Default: `true`


**ellipsoidSurfaceMaterial** - [[Material]]

The appearance of the surface where the sensor volume intersects the ellipsoid.

Default: `solid white`


**showEllipsoidHorizonSurfaces** - [[Boolean]]

Whether or not the surfaces formed where the sensor volume meets the ellipsoid horizon are shown.

Default: `true`


**ellipsoidHorizonSurfaceMaterial** - [[Material]]

The appearance of the surfaces formed where the sensor volume meets the ellipsoid horizon.

Default: `solid white`


**showDomeSurfaces** - [[Boolean]]

Whether or not dome surfaces are shown.

Default: `true`


**domeSurfaceMaterial** - [[Material]]

The appearance of the sensor volume's dome surfaces.

Default: `solid white`


**portionToDisplay** - [[SensorVolumePortionToDisplay]]

The portion of the sensor volume to display.

Default: `COMPLETE`


**environmentConstraint** - [[Boolean]]

Whether or not the sensor volume discards portions occluded by the environment, e.g. terrain or models.

Default: `false`


**showEnvironmentOcclusion** - [[Boolean]]

Whether or not the portion of the sensor volume occluded by the environment will be drawn with `environmentOcclusionMaterial`. Requires `environmentConstraint` to be true.

Default: `false`


**environmentOcclusionMaterial** - [[Material]]

The appearance of the portion of the sensor volume occluded by the environment.

Default: `solid white`


**showEnvironmentIntersection** - [[Boolean]]

Whether or not a line showing where the sensor volume intersects the environment will be drawn.

Default: `false`


**environmentIntersectionColor** - [[Color]]

The color of the line where the sensor volume intersects the environment.

Default: `white`


**environmentIntersectionWidth** - [[Double]]

The width of the line where the sensor volume intersects the environment, in meters.

Default: `5.0`


**showThroughEllipsoid** - [[Boolean]]

Whether or not a sensor volume intersecting the ellipsoid will be drawn through the ellipsoid and potentially out to the other side.

Default: `false`


**showViewshed** - [[Boolean]]

Whether or not the viewshed will be shown. A viewshed classifies geometry within the sensor volume as visible or occluded from its origin.

Default: `false`


**viewshedVisibleColor** - [[Color]]

The color of geometry within the sensor volume that is visible from its origin.

Default: `lime, 50% transparent`


**viewshedOccludedColor** - [[Color]]

The color of geometry within the sensor volume that is occluded from its origin.

Default: `red, 50% transparent`


**viewshedResolution** - [[Integer]]

The resolution of the viewshed, in pixels.

Default: `2048`


