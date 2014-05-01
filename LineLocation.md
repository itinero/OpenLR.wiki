## Unreferenced
### Binary

### Xml

## Referenced

Referenced decoding means decoding the LineLocation with knowledge about a road-network. This decoding step tries to match the LineLocation with an actual part of the road-network.

The OpenLR specification leave a lot of room for interpretation about how this is supposed to be done. The algorithm used in this OpenLR-implemenation is described here:

The algorithm will work with pairs of LocationReferencePoint starting with the start point of the lineLocation along the intermediates stopping with the stop point.

Per two LocationReferencePoints the following steps are taken:

1. Calculate candidate vertices: Find all vertices in a raduis of x-meters around the LocationReferencePoint and given them a score of (1-distance/x) or the distance from the LocationReferencePoint divided by the maximum allowed distance x and the inverted.
2. 

