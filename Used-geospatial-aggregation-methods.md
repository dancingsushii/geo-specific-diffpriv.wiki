In our project, we use 5 different geospatial aggregation methods. These are the following:
1) Geometric center
2) Bounding rectangle
3) Clustering of points ([DBSCAN](https://en.wikipedia.org/wiki/DBSCAN))
4) Hexagons
5) Aggregation per administrative units


***


## Geometric center
The terms center and centroid have a variety of different meanings and formulas, depending on the writer and/or software package in which they are implemented. There are also specific measures used for polygons, point sets, and lines so we treat each separately below. Centers or centroids are provided in many GIS packages for multiple polygons and/or lines, and in such cases the combined location is typically computed in the same manner as for point sets, using the centers or centroids of the individual objects as the input points.

The geometric center could be calculated differently depending on which data type it is applied (polygons, points, lines).
<img src="https://github.com/dancingsushii/geo-specific-diffpriv/blob/main/utils/Screenshot%202022-06-12%20at%2017.38.26.png" width="400">

Source: [PostGIS definition](https://postgis.net/docs/ST_Centroid.html)

## Bounding rectangle

Source: [Bounding box definition](https://postgis.net/docs/ST_Extent.html),
[Building BB polygon](https://postgis.net/docs/ST_MakeEnvelope.html)

## Clustering of points (DBSCAN)


Source: [DBSCAN clustering](https://postgis.net/docs/ST_ClusterDBSCAN.html)

## Hexagons

Source: [Hexagons](https://postgis.net/docs/ST_Hexagon.html)


## Aggregation per administrative units

Source: Have no idea how to implement it