This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# GroundElevationVolume

A volume originating at an object's position, defined by ground elevation angles, clock angles, and radial limits.

_Note: This type is an extension and may not be implemented by all CZML clients._

**Interpolatable**: no

## Properties

**show** - [[Boolean]]

Whether or not the entire volume will be shown.

Default: `true`


**minimumGroundElevationAngle** - [[Double]]

The minimum ground elevation angle, in radians, measured from the local horizontal at a point on the ellipsoid toward the volume's origin. It defines the outer (near-limb) boundary of the volume.

Default: `0.0`


**maximumGroundElevationAngle** - [[Double]]

The maximum ground elevation angle, in radians, measured from the local horizontal at a point on the ellipsoid toward the volume's origin. It defines the inner (near-nadir) boundary of the volume.

Default: `π / 2`


**minimumClockAngle** - [[Double]]

The minimum azimuthal clock angle, in radians, about the volume's nadir axis.

Default: `0.0`


**maximumClockAngle** - [[Double]]

The maximum azimuthal clock angle, in radians, about the volume's nadir axis.

Default: `2π`


**minimumRadius** - [[Double]]

The minimum radial extent of the volume, in meters from its origin.

Default: `0.0`


**maximumRadius** - [[Double]]

The maximum radial extent of the volume, in meters from its origin.

Default: `Infinity`


**showIntersection** - [[Boolean]]

Whether or not the intersection of the volume with the ellipsoid will be shown.

Default: `true`


**intersectionColor** - [[Color]]

The color of the line representing the intersection of the volume with the ellipsoid.

Default: `white`


**intersectionWidth** - [[Double]]

The width, in pixels, of the line representing the intersection of the volume with the ellipsoid.

Default: `1.0`


**showLateralSurfaces** - [[Boolean]]

Whether or not the lateral surfaces, i.e., the outer sides of the volume, are shown.

Default: `true`


**lateralSurfaceMaterial** - [[Material]]

The appearance of the volume's lateral surfaces, i.e., its outer sides.

Default: `solid white`


**showEllipsoidSurfaces** - [[Boolean]]

Whether or not the portion of the ellipsoid within the volume will be shown.

Default: `true`


**ellipsoidSurfaceMaterial** - [[Material]]

The appearance of the surface where the volume intersects the ellipsoid.

Default: `solid white`


**showDomeSurfaces** - [[Boolean]]

Whether or not dome surfaces are shown.

Default: `true`


**domeSurfaceMaterial** - [[Material]]

The appearance of the dome surfaces.

Default: `solid white`


**environmentConstraint** - [[Boolean]]

Whether or not the volume discards portions occluded by the environment, e.g. terrain or models.

Default: `false`


**showEnvironmentOcclusion** - [[Boolean]]

Whether or not the portion of the volume occluded by the environment will be drawn with `environmentOcclusionMaterial`. Requires `environmentConstraint` to be true.

Default: `false`


**environmentOcclusionMaterial** - [[Material]]

The appearance of the portion of the volume occluded by the environment.

Default: `solid white`


**showEnvironmentIntersection** - [[Boolean]]

Whether or not a line showing where the volume intersects the environment will be drawn.

Default: `false`


**environmentIntersectionColor** - [[Color]]

The color of the line where the volume intersects the environment.

Default: `white`


**environmentIntersectionWidth** - [[Double]]

The width of the line where the volume intersects the environment, in meters.

Default: `5.0`


**showThroughEllipsoid** - [[Boolean]]

Whether or not a volume intersecting the ellipsoid will be drawn through the ellipsoid and potentially out to the other side.

Default: `false`


**showViewshed** - [[Boolean]]

Whether or not the viewshed will be shown. A viewshed classifies geometry within the volume as visible or occluded from its origin.

Default: `false`


**viewshedVisibleColor** - [[Color]]

The color of geometry within the volume that is visible from its origin.

Default: `lime, 50% transparent`


**viewshedOccludedColor** - [[Color]]

The color of geometry within the volume that is occluded from its origin.

Default: `red, 50% transparent`


**viewshedResolution** - [[Integer]]

The resolution of the viewshed, in pixels.

Default: `2048`


