## Project Progress Notes before meeting with Berk Hoca

- We conducted model research and decided to work with SAM3.
- For the image processing pipeline, we created a Google Cloud Storage bucket and set up a virtual machine.
- We deployed SAM3 on a GPU-enabled server.
- We started extracting features based on the feature list we already had.
- We tried to analyze the spatial properties of these features by using their segmentation masks.
- We worked on sidewalk rectification and sidewalk width analysis.
- We visualized the results on an interactive map.

### Current Observations and Planned Improvements

- Intersections reduce the performance of our sidewalk quality analysis because directions and sidewalk structures change significantly at these points. We plan to adjust our approach to focus on different features at intersections, such as pedestrian crossings, wheelchair ramps, and traffic lights.
- To increase confidence and sidewalk visibility, we plan to capture Street View images not only along the road direction but also by directly focusing on the right and left sidewalks.
- We aim to map the relative positions of detected obstacles.

### Demonstration Ideas and Examples

- We can demonstrate the location and direction ambiguity problem observed at 531 intersections.
- Example cases:
  - `593_forward` → sidewalk score: 0–1  
  - `594_backward sidewalk1` → bollard detected successfully

### Data Quality Improvements

- We are analyzing the images and results collected so far to identify missing points and improve overall data quality.
- Possible improvements:
  - Increasing the number of samples collected along a single street.
  - Finding a way to prevent double counting while improving the current sampling approach, especially in areas with blocked visibility.
  - Capturing images from both sides of the street (right and left sidewalk focus).

Example image path:
`cv-urban-accessibility-bucket/streetview/polygon_4v/20260314T170625Z/0008_forward-left_40.9718925_29.0694276_79.1.jpg`