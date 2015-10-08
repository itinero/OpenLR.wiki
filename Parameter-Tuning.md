## Global Parameters

**MaxSettles**: The maximum vertices to settle during a dykstra search before failing. Can be set by:

```csharp
BasicRouter.MaxSettles = 65536;
```

## Decoder Parameters

**MaxVertexDistance**: The maximum distance from an edge to condider the option valid for decoding. Usually needs to be set to a lower value when decoding on almost identical value and possibly up to 40m for networks that are from different sources.
**CandidateSearchBoxSize**: The candididate search box size is the box to search within to find vertices having edges to project on. This can be se quite small (0.001) because it will increase automatically when no vertices are found.

The two parameters above can be set via the decoder constructor or one of the static helper methods. An example here for the NWB-encoder with MaxVertexDistance=10 and CandidateSearchBoxSize=0.001.

```csharp
var decoder = ReferencedNWBDecoder.CreateBinary(nwbGraph, 10, 0.001f);
```
## BuildPointAlongLine



## NWB Encoding

Assuming locations are already on edges:

- maxDistance: 20m
- boxSize: 0.1