This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# Packet

A JSON object describing either the document object or a single object, such as an aircraft, vehicle, or spacecraft.

**Interpolatable**: no

**Examples**:

```javascript
{
    "id": "Facility/AGI",
    "name": "AGI",
    "availability": "2012-03-15T10:00:00Z/2012-03-16T10:00:00Z",
    "description": "<p>Analytical Graphics, Inc. (AGI) develops commercial modeling and analysis software.</p>",
    "billboard": {
        "eyeOffset": {
            "cartesian": [ 0, 0, 0 ]
        },
        "horizontalOrigin": "CENTER",
        "image": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAACvSURBVDhPrZDRDcMgDAU9GqN0lIzijw6SUbJJygUeNQgSqepJTyHG91LVVpwDdfxM3T9TSl1EXZvDwii471fivK73cBFFQNTT/d2KoGpfGOpSIkhUpgUMxq9DFEsWv4IXhlyCnhBFnZcFEEuYqbiUlNwWgMTdrZ3JbQFoEVG53rd8ztG9aPJMnBUQf/VFraBJeWnLS0RfjbKyLJA8FkT5seDYS1Qwyv8t0B/5C2ZmH2/eTGNNBgMmAAAAAElFTkSuQmCC",
        "pixelOffset": {
            "cartesian2": [ 0, 0 ]
        },
        "scale": 1.5,
        "show": true,
        "verticalOrigin": "CENTER"
    },
    "label": {
        "fillColor": {
            "rgba": [ 0, 255, 255, 255 ]
        },
        "font": "11pt Lucida Console",
        "horizontalOrigin": "LEFT",
        "outlineColor": {
            "rgba": [ 0, 0, 0, 255 ]
        },
        "outlineWidth": 2,
        "pixelOffset": {
            "cartesian2": [ 12, 0 ]
        },
        "show": true,
        "style": "FILL_AND_OUTLINE",
        "text": "AGI",
        "verticalOrigin": "CENTER"
    },
    "position": {
        "cartesian": [ 1216469.9357990976, -4736121.71856379, 4081386.8856866374 ]
    }
}
```

```javascript
{
    "id": "document",
    "name": "My Document",
    "version": "1.0",
    "clock": {
        "interval": "2012-03-15T10:00:00Z/2012-03-16T10:00:00Z",
        "currentTime": "2012-03-15T10:00:00Z",
        "multiplier": 60,
        "range": "LOOP_STOP",
        "step": "SYSTEM_CLOCK_MULTIPLIER"
    }
}
```

```javascript
{
    "id": "My Object",
    "delete": true
}
```

## Properties

**id** - string

The ID of the object described by this packet. IDs do not need to be GUIDs, but they must uniquely identify an object within a CZML source and any other CZML sources loaded into the same scope. If omitted, the client assigns a unique ID, which prevents later packets from adding data to the object.


**delete** - boolean

Whether all existing data for the object identified by `id` will be deleted. If true, all other properties in this packet will be ignored.


**name** - string

The name of the object. It does not have to be unique and is intended for user consumption.


**parent** - string

The ID of the parent object, if any.


**description** - [[String]]

An HTML description of the object.


**clock** - [[Clock]]

The clock settings for the entire data set. Only valid on the document object.


**version** - string

The CZML version being written. Only valid on the document object.


**availability** - [[TimeIntervalCollection]]

The time intervals during which an object's data is available. An object is not displayed outside its availability. If not specified, the object is considered available for all time. The property may be a single interval string or an array of interval strings. A later packet can replace the availability if it changes or if a constraint on the object's availability is identified later. For example, an object initially considered available for all time may later have its availability limited to finite intervals. Availability is scoped to a CZML stream; within a stream, the last availability for an object is in effect.

Default: `0000-00-00T00:00:00Z/9999-12-31T24:00:00Z`


**properties** - [[CustomProperties]]

A set of custom properties for this object.


**position** - [[Position]]

The position of the object in the world. The position has no direct visual representation, but it is used to locate billboards, labels, and other graphical items attached to the object.

**Examples**:

```javascript
{
    "id": "MyObject",
    "position": {
        "cartographicDegrees": [
            -75.0, 40.0, 0.0
        ]
    }
}
```

```javascript
{
    "id": "InternationalSpaceStation",
    "position": {
        "interpolationAlgorithm": "LAGRANGE",
        "interpolationDegree": 5,
        "referenceFrame": "INERTIAL",
        "epoch": "2012-05-02T12:00:00Z",
        "cartesian": [
            0.0, -6668447.2211117, 1201886.45913705, 146789.427467256,
            60.0, -6711432.84684144, 919677.673492462, -214047.552431458,
            90.0, -6721319.92231553, 776899.784034099, -394198.837519575,
            150.0, -6717826.447064, 488820.628328182, -752924.980158179,
            180.0, -6704450.41462847, 343851.784836767, -931084.800346031,
            240.0, -6654518.44949696, 52891.726433174, -1283967.69137678
        ]
    }
}
```


**orientation** - [[Orientation]]

The orientation of the object in the world. The orientation has no direct visual representation, but it is used to orient models, cones, pyramids, and other graphical items attached to the object.


**viewFrom** - [[ViewFrom]]

A suggested initial viewpoint offset when tracking an object, specified as a Cartesian position relative to the object's `position`. It is typically expressed in the local east, north, up frame.


**billboard** - [[Billboard]]

A viewport-aligned image, sometimes called a marker.


**box** - [[Box]]

A rectangular cuboid.


**corridor** - [[Corridor]]

A region surrounding a sequence of positions, with a specified width.


**cylinder** - [[Cylinder]]

A cylinder, truncated cone, or cone defined by a length and top and bottom radii.


**ellipse** - [[Ellipse]]

An ellipse.


**ellipsoid** - [[Ellipsoid]]

An ellipsoid defined by three radii.


**label** - [[Label]]

A text label.


**model** - [[Model]]

A glTF 3D model.


**path** - [[Path]]

A path is a polyline defined by an object's motion over time. Its vertices are sampled from the object's `position`.


**point** - [[Point]]

A point displayed as a viewport-aligned circle.


**polygon** - [[Polygon]]

A closed region defined by an outer boundary and optional interior holes.


**polyline** - [[Polyline]]

A line defined by a sequence of `positions`.


**polylineVolume** - [[PolylineVolume]]

A volume defined by a two-dimensional shape extruded along a polyline.


**rectangle** - [[Rectangle]]

A region specified by west and east longitudes and south and north latitudes.


**tileset** - [[Tileset]]

A 3D Tiles tileset.


**wall** - [[Wall]]

A vertical surface defined along a sequence of positions.


**agi_conicSensor** - [[ConicSensor]]

A conical sensor volume originating at the object's `position` and oriented by its `orientation`.


**agi_customPatternSensor** - [[CustomPatternSensor]]

A sensor volume originating at the object's `position` and oriented by its `orientation`, with a boundary defined by `directions`.


**agi_rectangularSensor** - [[RectangularSensor]]

A rectangular-pyramid sensor volume originating at the object's `position` and oriented by its `orientation`.


**agi_groundElevationVolume** - [[GroundElevationVolume]]

A volume originating at the object's `position` and oriented by its `orientation`, defined by ground elevation angles, clock angles, and radial limits.


**agi_fan** - [[Fan]]

A fan originating at the object's `position` and oriented by its `orientation`, defined by a list of outward `directions` and a radial extent.


**agi_vector** - [[Vector]]

A graphical vector originating at the object's `position` and extending in a specified direction for a specified length.


