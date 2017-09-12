Recognition and location of objects is an essential component for any cognitive science
researcher/practitioner to test the practical approachability of their research. Before the advent of 3d
scanners (RGB-D cameras), practitioners often manipulated the 2d image and extrapolated the object to
appear as a 3d structure, and the distance or location of the object was obtained through the IR sensor
obstructing the infrared rays. Both the tasks were independent of each other and had their own subset of
problems in the real world. Later the invention of 3d scanners narrowed the problems by incorporating
two independent tasks into a single one. The depth image of an RGB-D camera is given by a pattern of
points(obtained from infrared rays objected by all the objects from the environment) along with the
colored image. Further challenges of detecting, recognizing and locating objects from the huge point
set is where the world stands to address. This document attempts to incorporate such a problem in a
simple blocks-world environment with the help of the point cloud library (PCL). The environment is
set in a closed room containing five colored blocks on a table along with some chairs and computers.
This document describes an approach to obtain the shape of the 3d blocks and their point location by
purging the other points from the environment in a six stage process.