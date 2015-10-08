## Global Parameters

**MaxSettles**: The maximum vertices to settle during a dykstra search before failing. Can be set by:

```csharp
BasicRouter.MaxSettles = 65536;
```

## Decoder Parameters

**MaxVertexDistance**: The maximum distance from an edge to condider the option valid for decoding. Usually needs to be set to a lower value when decoding on almost identical value and possibly up to 40m for networks that are from different sources.
**CandidateSearchBoxSize**: The candididate search box size is the box to search within to find vertices having edges to project on. This can be se quite small (0.001) because it will increase automatically when no vertices are found.

The two parameters above can be set via the decoder constructor or one of the static helper methods. An example here for the NWB-encoder with **MaxVertexDistance=10m** and **CandidateSearchBoxSize=0.001**.

```csharp
var decoder = ReferencedNWBDecoder.CreateBinary(nwbGraph, 10, 0.001f);
```

## Extension method parameters

For BuildPointAlongLineLocation:

```csharp
/// <summary>
/// Builds a point along line location.
/// </summary>
/// <returns></returns>
public static ReferencedPointAlongLine BuildPointAlongLine(this ReferencedEncoderBase encoder, 
     GeoCoordinate location, Meter maxDistance, double boxSize = 0.01)
{
   // ** snip **
}
```

**MaxDistance** : The maximum distance from the closest edge before building the location fails.
**BoxSize**: The box search size similar to the decoder **CandidateSearchBoxSize** setting. This parameters needs to be set a bit larger because locations given will not match exactly with vertices in the network. A value of **BoxSize=0.01** is reasonable.
## NWB Encoding

Assuming locations are already on edges:

- maxDistance: 20m
- boxSize: 0.1