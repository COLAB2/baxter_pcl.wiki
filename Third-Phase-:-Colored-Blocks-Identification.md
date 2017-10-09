Blocks are identified using the conditionAnd, PackedRGBComparison, ConditionalRemoval functions from the PCL library. Each block is identified by its color and we identify each color by specifying the RGB ranges of each color.

# How to identify RGB ranges of the colored block in the point cloud?

In the rviz GUI window, use the selection option towards the top and select the points of a specific color, you can find the RGB values of the selected points in the selection panel, using these points manually compute the range of RGB values for each color.

![Colored blocks](https://github.com/mclumd/baxter_pcl/blob/master/images/outlier.png)



