# Project Plan

## Overview

Develop a computer vision system that assesses sidewalk accessibility/walkability from Google Street View images, generates walkability scores, and provides optimal accessible routes with visual explanations.

## Methodology

#### 1. Sampling
- Extract street coordinates for the target area (Caddebostan, TBD)
- Fetch corresponding images from the Google Street View API
- Upload images to cloud storage bucket

#### 2. Analysis
- Define the set of accessibility features to detect
- Approach options:
  - Option A: Separate specialized models per feature
  - Option B: Single model that analyzes all features at once
  - Option C (Hybrid): Combination of both, **preferred**

#### 3. Scoring
- Determine feature importance weights
  - Option A: Conduct a survey to gather user/expert input
  - Option B: Use existing accessibility standards/guidelines
  - Option C: Data-driven approach (learn weights from labeled examples)
  - TBD — method to be finalized
- Generate accessibility scores per segment

#### 4. Walkable Route Algorithm
- Use segment-level scores to compute optimal accessible routes

#### 5. Visualization & Reporting
- Display segmentation masks as visual explanations
- Generate accessibility/walkability reports per area/route

## Timeline

| Phase | Tasks | Period |
|-------|-------|--------|
| **Phase 1: Data & Pipeline** | Coordinate extraction, Street View API pipeline, cloud storage setup | Feb 9 – Feb 28 |
| **Phase 2: Model & Features** | Feature list finalization, segmentation model experiments, hybrid approach implementation | Mar 1 – Mar 29 |
| **🔶 Midterm Report** | **Working pipeline + initial segmentation results** | **Mar 29** |
| **Phase 3: Scoring** | Feature importance method decision, scoring methodology, per-segment score generation | Mar 30 – Apr 25 |
| **Phase 4: Routing & Visualization** | Walkable route algorithm, map visualization, segmentation mask overlays | Apr 26 – May 23 |
| **Phase 5: Reports & Polish** | Report generation, testing, documentation, final presentation prep | May 24 – Jun 11 |
| **🔶 Final Presentation** | **Project demo and presentation** | **Jun 11** |