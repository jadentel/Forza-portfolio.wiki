# GPX analysis

## Introduction

GPX is a common file format for storing GPS data. It is used by many GPS devices and software applications. This document outlines the analysis of the GPX file format and the requirements for the GPX analysis feature. In our research we looked for the ability to extract the following information from the GPX file:

1. The total distance of the route
2. The total time taken to complete the route
3. The average speed of the route
4. The maximum speed of the route
5. Elevation data

## GPX File Format

The GPX file format is an XML schema designed as a common GPS data format for software applications. It can be used to describe waypoints, tracks, and routes. The GPX file format is an open standard, and is widely used for exchanging GPS data between GPS software applications. 

### GPX Schema

The GPX schema is defined by the following 4 XML elements:

- `wpt` - A waypoint
- `rte` - A route
- `trk` - A track
	- `trkseg` - A track segment
		- `trkpt` - A track point

### Parsing GPX Files with gpxpy

The `gpxpy` library is a Python library for parsing GPX files. It provides a simple interface for extracting data from GPX files. The library can be installed using the following command:

```bash
pip install gpxpy
```

The following code snippet demonstrates how to parse a GPX file using the `gpxpy` library:

```python
import gpxpy
gpx = gpxpy.parse(route.gpx_data)
```

We can then loop through the way-points and tracks:

```python
for track in gpx.waypoints:
    # Access the waypoint
```

```python
for track in gpx.tracks:
	for segment in track.segments:
		for point in segment.points:
			# Access the track point
```

## Displaying GPX Data with folium

The `folium` library is a Python library for creating interactive maps. It can be used to display GPX data on a map. The library can be installed using the following command:

```bash
pip install folium
```

The following code snippet demonstrates how to display GPX data on a map using the `folium` library:

```python
import folium
map = folium.Map(location=[51.5074, 0.1278], zoom_start=12)
```

Loop through the track points and add markers to the map:

```python
for track in gpx.tracks:
	for segment in track.segments:
		for point in segment.points:
			folium.Marker([point.latitude, point.longitude]).add_to(map)
```

Display the map:

```python
return map._reper_html()
```
