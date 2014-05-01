## Unreferenced
### Binary

### Xml

## Referenced

Referenced decoding means decoding the LineLocation with knowledge about a road-network. This decoding step tries to match the LineLocation with an actual part of the road-network.

The OpenLR specification leave a lot of room for interpretation about how this is supposed to be done. The algorithm used in this OpenLR-implemenation is described here:

First the LocationReferencePoints (LRP) will be matched to the nework and each match will recieve a score:

1. Calculate candidate vertices: Find all vertices in a radius of x-meters around the LRP and given them a score of (1-distance/x) or the distance from the LRP divided by the maximum allowed distance x and the inverted.
2. For each candidate vertex find all candidate edges: Get all outgoing edges that match the FormOfWay (FOW) and FunctionalRoadClass (FRC) in the LRP and calculate a score based on the matching (1 being the best possible match, 0 being the worst possible match).
3. Calculate score for each pair of candidate vertex/edge: Add scores of vertex and edge to get a scrore for each pair and keep them associated with the LRP .

After the scores are calculated a search for a best match can start using a backtracking algorithm. For each sequential pair of LRP's the following steps are used:

1. Set the last score to 0.
2. Select the best scoring vertex/edge pair from the source LRP.
3. Select the best scoring vertex/edge pair from the target LRP.
4. Calculate the shortest path from the source to target using the minimum FRC set on the source LRP. The route has a score on how good a match is found with the minimum FRC. Again 1 is best possible, 0 worst.
5. Check the first edge of the route for a match with the selected edge. Calculate a score again for the match. 1 is best possible, 0 is worst.
6. Calculate the total score  by adding all scores together.
7. If the last score is higher than the current score a good match was found.
8. If not then backtrack to step 2 excluding already checked pairs source/target pairs.

When we do the above for each pair of sequential LRP's a solution has been found.