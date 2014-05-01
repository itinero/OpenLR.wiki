## Unreferenced
### Binary

### Xml

## Referenced

Referenced decoding means decoding the LineLocation with knowledge about a road-network. This decoding step tries to match the LineLocation with an actual part of the road-network.

The OpenLR specification leave a lot of room for interpretation about how this is supposed to be done. The algorithm used in this OpenLR-implemenation is described here:

The algorithm will work with pairs of LocationReferencePoint starting with the start point of the lineLocation along the intermediates stopping with the stop point.

Per two LocationReferencePoints the following steps are taken:

1. Calculate candidate vertices: Find all vertices in a raduis of x-meters around the LocationReferencePoint and given them a score of (1-distance/x) or the distance from the LocationReferencePoint divided by the maximum allowed distance x and the inverted.
2. For each candidate vertex find all candidate edges: Get all outgoing edges that match the FormOfWay and FunctionalRoadClass in the LocationReferencePoint and calculate a score based on the matching (1 being the best possible match, 0 being the worst possible match).
3. Calculate score for each pair of candidate vertex/edge: Multiply scores of vertex and edge to get a scrore for each pair.
4. Choose the best pair.
5. Calculate the shortest path to the next LocationReferencePoint.

