This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# ViewFrom

A suggested initial viewpoint offset when tracking an object, specified as a Cartesian position relative to the object's `position`. It is typically expressed in the local east, north, up frame.

**Extends**: [[InterpolatableProperty]]

**Extends**: [[DeletableProperty]]

**Interpolatable**: yes

**Examples**:

```javascript
{
    "viewFrom": {
        "cartesian": [ 4.3, 0.1, 2.6 ]
    }
}
```

## Properties

**cartesian** - [[Cartesian3Value]]

The offset specified as a three-dimensional Cartesian value `[X, Y, Z]`, in meters.


**reference** - [[ReferenceValue]]

The offset specified as a reference to another property.


