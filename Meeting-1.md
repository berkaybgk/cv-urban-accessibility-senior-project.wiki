# Meeting 1 – February 21, 2026

**Participants:** Talha Özdoğan, Berkay Gök

Project scope and initial pipeline implementation were discussed.

#### Scope Discussion
  - Discussed the scope and boundaries of the project
  - Need to finalize and confirm with the advisor in the next meeting

#### Pipeline Implementation
  - Built the data pipeline: fetches street view images via the Google Street View API and uploads them to a cloud storage bucket

#### Segmentation Model Exploration
  - Tried multiple segmentation models and compared results in notebooks
  - Models explored include Mask2Former, SegFormer, Grounded SAM 2, and SAM 3
  - Evaluated their performance on street view images for sidewalk obstruction detection
  - Decided to proceed with SAM 3 as the primary segmentation model due to its text-prompted, open-vocabulary capabilities

#### Action Items
  - Discuss and finalize the project scope with the advisor
  - Continue refining segmentation results with SAM 3
  - Finalize the project plan