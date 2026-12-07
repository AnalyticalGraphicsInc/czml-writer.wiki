CZML is a JSON format, meaning that a valid CZML document is also a valid JSON document. A CZML document contains a single JSON array where each object element in the array is a CZML [[Packet]]. The first packet is generally the document packet, which identifies the format version. The remaining packets describe objects in the scene, such as a vehicle, aircraft, or spacecraft.

```json
[
  {
    "id": "document",
    "version": "1.0"
  },
  {
    "id": "GroundControlStation",
    "position": {
      "cartographicDegrees": [-75.5, 40.0, 0.0]
    },
    "point": {
      "color": { "rgba": [0, 0, 255, 255] }
    }
  },
  {
    "id": "Spacecraft",
    "position": {
      "epoch": "2012-01-01T00:00:00Z",
      "cartesian": [
        0,    6778137.0,       0.0, 0.0,
        600,  5277000.0, 4254000.0, 0.0,
        1200, 1437000.0, 6624000.0, 0.0
      ],
      "referenceFrame": "INERTIAL"
    },
    "model": {
      "gltf": "spacecraft.glb"
    }
  }
]
```

Object packets normally have an `id` property identifying the object they describe. IDs do not need to be GUIDs, but they must uniquely identify an object within a CZML source and any other CZML sources loaded into the same scope. The document packet uses the reserved ID `"document"`. If an `id` is not specified, the client assigns a unique ID, which prevents later packets from adding data to the object.

In addition to the `id`, [Packets](Packet) contain additional properties defining graphical items to draw related to the object. In the example above, we've specified that the "GroundControlStation" object has a fixed [[Position]] at [WGS 84](https://en.wikipedia.org/wiki/World_Geodetic_System) longitude -75.5 degrees, latitude 40.0 degrees, and height 0.0 meters, and that a blue [[Point]] is drawn at its location.

There are many standard properties defined for CZML, including properties for adding [points](Point), [billboards](Billboard), [models](Model), [lines](Polyline), and other graphics to the scene. The available properties are described in detail on the [[Packet]] page, and linked pages for sub-properties and sub-types. On this page, we are primarily concerned with how the data is structured. For example, we describe how a property can be specified such that it has two different values over two different intervals of time.

## Intervals

In the most general case, the value of a CZML property is a JSON array, where each element in the array is an object defining the value of the property for a different interval of time. The interval described by any given object is specified using an [ISO 8601 interval](https://en.wikipedia.org/wiki/ISO_8601#Time_intervals) string in the `interval` property.

```json
{
  "id": "myObject",
  "point": {
    "pixelSize": [
      {
        "interval": "2012-04-30T12:00:00Z/2012-04-30T13:00:00Z",
        "number": 5
      },
      {
        "interval": "2012-04-30T13:00:00Z/2012-04-30T14:00:00Z",
        "number": 6
      }
    ]
  }
}
```

Here we define the `pixelSize` property over two intervals, the first interval from noon to 1:00 PM UTC during which the value is 5, and the other interval from 1:00 PM to 2:00 PM UTC during which the value is 6. The value will change instantly when crossing the boundary between two intervals. We use `number` to indicate the value because `pixelSize` is a number-type property. Some properties, notably properties that represent position, allow the value to be specified in multiple formats, such as a Cartesian X,Y,Z position or a Cartographic longitude, latitude, height position. The page for each type lists the types of data supported for each property, and the value names to use with each.

The `interval` property is optional. If it is not specified, the interval is assumed to span all time. It doesn't make much sense to specify multiple infinite intervals, or intervals that overlap in general, but if you do, the one later in the CZML file or stream takes precedence.

In the common case that the property has a value over just one interval, the array of intervals can be omitted entirely.

```json
{
  "id": "myObject",
  "point": {
    "pixelSize": {
      "interval": "2012-04-30T12:00:00Z/2012-04-30T14:00:00Z",
      "number": 5
    }
  }
}
```

Just as before, the `interval` property can be omitted if it spans all time. For properties with simple values, like the number property shown above, and with a single value for all time, the value can be given even more compactly:

```json
{
  "id": "myObject",
  "point": {
    "pixelSize": 5
  }
}
```

This abbreviated notation is valid for any property whose value can be represented with one of the simple JSON data types: string, number, or boolean.

## Composite Values

More complicated composite values, such as a Cartesian position or a color, are represented using JSON arrays. For a Cartesian position, the array has three elements, corresponding to the X, Y, and Z components of the position, respectively.

```json
{
  "id": "myObject",
  "position": {
    "cartesian": [1.0, 2.0, 3.0]
  }
}
```

The `cartesian` member identifies the array as a Cartesian value. The array itself cannot be used as the value of `position`. The enclosing object may include an `interval`.

## Sampled Property Values

So far, we've discussed how to specify a single value for a property for all time, and how to specify different values for a property over different discrete intervals. Some properties also allow you to specify time-tagged samples which the client will interpolate over to compute the value of the property at any given time. Times are specified using [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) strings.

```json
{
  "id": "myObject",
  "position": {
    "cartesian": [
      "2012-04-30T12:00Z", 1.0, 2.0, 3.0,
      "2012-04-30T12:01Z", 4.0, 5.0, 6.0,
      "2012-04-30T12:02Z", 7.0, 8.0, 9.0
    ]
  }
}
```

Here we're specifying that the value is `[1.0, 2.0, 3.0]` at noon, `[4.0, 5.0, 6.0]` one minute later, and `[7.0, 8.0, 9.0]` a minute after that. If the client's current clock is 30 seconds past noon, the value will be a linear interpolation between `[1.0, 2.0, 3.0]` and `[4.0, 5.0, 6.0]`, or `[2.5, 3.5, 4.5]`.

For succinctness, times can also be specified as seconds since an epoch time. This is usually the preferred encoding for a series of samples because the epoch is written only once.

```json
{
  "id": "myObject",
  "position": {
    "epoch": "2012-04-30T12:00Z",
    "cartesian": [
      0.0, 1.0, 2.0, 3.0,
      60.0, 4.0, 5.0, 6.0,
      120.0, 7.0, 8.0, 9.0
    ]
  }
}
```

Finally, properties using time-tagged samples can optionally specify sub-properties to control interpolation.

```json
{
  "id": "myObject",
  "position": {
    "epoch": "2012-04-30T12:00Z",
    "cartesian": [
      0.0, 1.0, 2.0, 3.0,
      10.0, 4.0, 5.0, 6.0,
      20.0, 7.0, 8.0, 9.0,
      30.0, 10.0, 18.0, 19.0,
      40.0, 11.0, 19.0, 20.0,
      50.0, 12.0, 20.0, 21.0
    ],
    "interpolationAlgorithm": "LAGRANGE",
    "interpolationDegree": 5
  }
}
```

The `interpolationAlgorithm` specifies the algorithm to use to interpolate a value at a different time from the provided data. The supported values are `LINEAR`, `LAGRANGE`, and `HERMITE`. The `interpolationDegree` property specifies the degree of the polynomial to use for interpolation. If these properties are not specified, linear interpolation is used. See [[InterpolatableProperty]] for a full list of the properties relating to interpolation.

It is not necessary for the time of every sample to fall within the interval that contains it, but the samples will not be used outside their interval. This can be used to provide better accuracy with higher-degree interpolation.

## Streaming

A complete CZML document is a JSON array. For incremental updates, an application can instead process individual packets.

Packet syntax does not depend on transport. Applications may load a complete document or receive packets incrementally over HTTP, WebSocket, or server-sent events (SSE). The following is one valid SSE encoding, with each event carrying one complete JSON packet:

```text
event: czml
data: {"id":"document","version":"1.0"}

event: czml
data: {"id":"GroundControlStation","position":{"cartographicDegrees":[-75.5,40.0,0.0]}}

```

The browser raises a `czml` event for each packet, then the application can parse `event.data` and process the resulting CZML packet sequentially.

So far, we've implied that a single object is represented using a single packet that describes all of the graphics associated with that object. But this is not necessarily the case. A single CZML stream or document can contain multiple packets with the same `id`, describing different aspects of the same object.

In fact, in some cases, two packets can even describe the same property of an object. This is useful when the property is defined over many intervals or when an interval contains many time-tagged samples. By breaking the complete definition of a property into multiple packets, we can get relevant data into Cesium sooner, in order to minimize the delay before the scene is rendered.

When a client receives a CZML packet, it walks through each property contained in the packet. Then, for each property, it walks through each interval over which the property is defined. For each interval, it determines if the specified interval has already been defined for the property. If the interval has already been defined, the existing interval is updated; otherwise, a new one is created.

When updating an existing interval, any provided sub-property value replaces the existing value, if any. The only exception is when both the previous property value and the new property value contain time-tagged samples. In that case, the samples are added to the list of samples for that interval.

When a new interval overlaps existing intervals, the new interval takes precedence and the existing intervals are truncated or removed entirely. This is important to keep in mind because later intervals will be tested against the truncated intervals when determining whether the interval is new or an update to an existing one.

The samples in an interval must be ordered by increasing time within a single packet. Across packets, however, it is not necessary for the samples to be provided in any particular order. However, care must be taken to ensure reasonable interpolation when streaming non-contiguous samples.

## Availability

In addition to the `id` property, CZML packets have an additional special property: `availability`.

```json
{
  "id": "Aircraft",
  "availability": "2012-04-30T12:00:00Z/2012-04-30T14:00:00Z"
}
```

The `availability` property indicates when data for an object is available. If data for an object is known to be available at the current animation time, but the client does not yet have that data (presumably because it will arrive in a later packet), the client could pause with a message like "Buffering..." while it waits to receive the data. The property can be a single string specifying a single interval, or an array of strings representing intervals.

A later Cesium packet can update this availability if it changes or is found to be incorrect. For example, an SGP4 propagator may report availability for all time, but then later the propagator throws an exception and the availability needs to be adjusted. If this optional property is not present, the object is assumed to be available for all time. Availability is scoped to a particular CZML stream, so two different streams can list different availability for a single object. Within a single stream, the last availability stated for an object is the one in effect and any availabilities in previous packets are ignored. If an object is available at a time, the client expects the object to have at least one property, and it expects all properties that it needs to be defined at that time. If the object doesn't have any properties, or a needed property is defined but not at the animation time, the client could pause animation and wait for more data.

## Custom Properties

Use the packet's `properties` member for custom data. Each custom property can use the same constant, interval, and sampled-value patterns as standard properties. Cesium exposes these values as entity properties, but custom graphical behavior requires support in the consuming application.

```json
{
  "id": "myObject",
  "properties": {
    "temperature": {
      "number": 23.5
    }
  }
}
```
