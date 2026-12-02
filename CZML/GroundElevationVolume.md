This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# GroundElevationVolume

A volume defined by maximum and minimum ground elevation angles, clock angles, and radial limits.

_Note: This type is an extension and may not be implemented by all CZML clients._

**Interpolatable**: no

## Properties

**show** - [[Boolean]]

Whether or not the entire volume is shown.

Default: `true`


**minimumGroundElevationAngle** - [[Double]]

The minimum ground elevation angle of the volume.

Default: `0.0`


**maximumGroundElevationAngle** - [[Double]]

The maximum ground elevation angle of the volume.

Default: `π`


**minimumClockAngle** - [[Double]]

The minimum clock angle limit of the volume.

Default: `0.0`


**maximumClockAngle** - [[Double]]

The maximum clock angle limit of the volume.

Default: `2π`


**minimumRadius** - [[Double]]

The minimum radial limit of the volume.

Default: `0.0`


**maximumRadius** - [[Double]]

The maximum radial limit of the volume.

Default: `Infinity`


**showIntersection** - [[Boolean]]

Whether or not the intersection of the volume with the Earth is shown.

Default: `true`


**intersectionColor** - [[Color]]

The color of the intersection of the volume with the Earth.

Default: `white`


**intersectionWidth** - [[Double]]

The width of the intersection in pixels.

Default: `1.0`


**showLateralSurfaces** - [[Boolean]]

Whether or not the lateral surfaces, i.e., the outer sides of the volume, are shown.

Default: `true`


**lateralSurfaceMaterial** - [[Material]]

The material to use for the volume's lateral surface, i.e., the outer sides of the volume.

Default: `solid white`


**showEllipsoidSurfaces** - [[Boolean]]

Whether or not ellipsoid surfaces are shown.

Default: `true`


**ellipsoidSurfaceMaterial** - [[Material]]

The material to use for the volume's ellipsoid surfaces.

Default: `solid white`


**showDomeSurfaces** - [[Boolean]]

Whether or not dome surfaces are shown.

Default: `true`


**domeSurfaceMaterial** - [[Material]]

The material to use for the volume's dome surfaces.

Default: `solid white`


**environmentConstraint** - [[Boolean]]

Whether or not the volume will be occluded by objects in the current view of the environment, e.g. visible terrain or models.

Default: `false`


**showEnvironmentOcclusion** - [[Boolean]]

Whether or not the portion of the volume occluded by the environment will be drawn with the environmentOcclusionMaterial.

Default: `false`


**environmentOcclusionMaterial** - [[Material]]

The material to use for the portion of the volume occluded by the environment.

Default: `solid white`


**showEnvironmentIntersection** - [[Boolean]]

Whether or not a line showing where the volume intersects the environment will be drawn.

Default: `false`


**environmentIntersectionColor** - [[Color]]

The color of the intersection line between the volume and the environment.

Default: `white`


**environmentIntersectionWidth** - [[Double]]

The width in meters of the intersection line between the volume and the environment.

Default: `5.0`


**showThroughEllipsoid** - [[Boolean]]

Whether or not a volume intersecting the ellipsoid is drawn through the ellipsoid and potentially out to the other side.

Default: `false`


**showViewshed** - [[Boolean]]

Whether or not the viewshed of the volume will be drawn.

Default: `false`


**viewshedVisibleColor** - [[Color]]

The color of the scene geometry that is visible to the volume.

Default: `lime, 50% transparent`


**viewshedOccludedColor** - [[Color]]

The color of the scene geometry that is not visible to the volume.

Default: `red, 50% transparent`


**viewshedResolution** - [[Integer]]

The resolution in pixels of the viewshed.

Default: `2048`


