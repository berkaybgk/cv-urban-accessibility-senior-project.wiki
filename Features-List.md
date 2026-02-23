# Potential Features List

Potential accessibility criteria to detect and score from Google Street View images.

## 1. Sidewalk Obstructions

#### 1.1 Fixed Obstructions
- [ ] Utility poles / signposts
- [ ] Fire hydrants
- [ ] Utility boxes / electrical cabinets
- [ ] Bollards
- [ ] Street furniture (benches, phone booths, ATMs)
- [ ] Trees


#### 1.2 Temporary / Movable Objects
- [ ] Construction blocking the pedestrian path
- [ ] Trash containers / dumpsters
- [ ] Parked vehicles on the sidewalk (cars, motorcycles)
- [ ] Parked e-scooters / bicycles
- [ ] Street vendors / stalls
- [ ] Outdoor dining furniture (tables, chairs, barriers)


## 2. Sidewalk Properties

#### 2.1 Dimensions
- [ ] Sidewalk width
- [ ] Sidewalk / curb height

#### 2.2 Slope
- [ ] Longitudinal slope (along the path)
- [ ] Cross-slope (perpendicular to the path)

#### 2.3 Surface
- [ ] Surface type: cobblestone vs. flat concrete/asphalt
- [ ] Surface deterioration / damage (cracks, potholes, uneven tiles)
- [ ] Puddles / drainage issues

#### 2.4 Continuity
- [ ] Missing sidewalk segments
- [ ] Abrupt endings or gaps

## 3. Accessibility Infrastructure

#### 3.1 Ramps
- [ ] Presence of curb ramps
- [ ] Curb ramp quality (slope angle, width, lip height)

#### 3.2 Wayfinding & Safety
- [ ] Tactile paving / detectable warning surfaces
- [ ] Faded pedestrian crossings
- [ ] Accessible pedestrian signals (audible / vibrotactile)

## 4. Urban Context

#### 4.1 Traffic
- [ ] Traffic lights
- [ ] Traffic volume / proximity to fast-moving traffic
- [ ] Lane count of roads to cross
- [ ] Median / refuge islands at crossings
- [ ] Distance between crossings

#### 4.2 Environment
- [ ] Building density
- [ ] Excessive turns
- [ ] Buffer zone between sidewalk and road


-----

# Potential Queries to Match in Our Extracted Images

## Forward/Backward Facing Images
### Sidewalk Continuity

- sidewalk
- missing or interrupted sidewalk
- fully blocked sidewalk path

### Surface & Slope

- sloped sidewalk
- uneven or damaged sidewalk surface

### Crossings & Traffic Interface

- marked pedestrian crossing
- faded or missing pedestrian crossing
- curb ramp at crossing
- pedestrian traffic signal
- road with multiple lanes to cross
- sidewalk exposed to fast-moving traffic

### Wayfinding

- tactile paving or detectable warning surface


## Left/Right Facing Images
### Obstructions

- fixed obstruction on sidewalk
- temporary obstruction on sidewalk
- parked vehicle or scooter on sidewalk

### Surface & Drainage

damaged or uneven sidewalk surface
- puddle or standing water on sidewalk
- cobblestone or irregular paving

### Dimensions & Slope

- very narrow sidewalk
- cross-sloped sidewalk

### Buffer & Road Interface

- no buffer between sidewalk and road
- buffer zone between sidewalk and road

### Accessibility Infrastructure

- tactile paving or detectable warning surface
- curb ramp at crossing
- damaged or non-compliant curb ramp