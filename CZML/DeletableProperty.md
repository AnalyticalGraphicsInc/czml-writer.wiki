This page describes the possible content of a CZML document or stream. Please read [[CZML Structure]] for an explanation of how a CZML document is put together.

# DeletableProperty

The base schema for a property whose value may be deleted.

**Interpolatable**: no

## Properties

**delete** - boolean

Whether existing samples or interval data for this property will be deleted. Data will be deleted for the containing interval or, if there is no containing interval, for all time. If true, all other properties in this property will be ignored.


