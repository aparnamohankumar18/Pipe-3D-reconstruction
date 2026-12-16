# Pipe-3D-reconstruction
Modelled a 3D reconstruction using AI and modelling from video of pipes with a camera.


This project measures the gaps between pipes using only a camera video. A pretrained 3D reconstruction model, VGGT (Visual Geometry Grounded Transformer), turns 32 frames from each video into camera poses, depth maps and a 3D point cloud, with no model training on our side. Python code then pools the points from all frames, finds four equal pipes in a row, and fits a cylinder to each one. 

# 
Because VGGT's scale is arbitrary, the known pipe diameter of 76.33 mm (the median of the four fitted diameters) is used as the ruler. Each gap is the distance between two pipe axes minus both radii. The notebook runs on Kaggle, with a GPU for VGGT and a CPU for detection and fitting. We ran it on 13 videos of the same four pipes, where the real gaps are 27.43, 30.99 and 18.75 mm. 

#
Eight files were measured, which is five distinct results because three repeat other files exactly, and five files were not measured because automatic detection did not find four pipes. Across the five distinct videos the average error is 6.9 mm. Gap A–B reads about 9 mm too large and C–D about 8 mm too small. Known limits are scale drift along the camera path, glare, and views that show only one or two pipes at a time. Check the VGGT model licence before any commercial use.
