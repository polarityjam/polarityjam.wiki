<a name="top" />

[**HOME**](Home) » [**Methods**](methods)


# 1. Segmentation

Segmentation of input image(s) are done with [cellpose](https://github.com/MouseLand/cellpose).

 Cellpose is a generalist algorithm for cell and nucleus segmentation. Cellpose uses a neural network that was trained to predict horizontal and vertical gradients of topological maps, together with a binary map indicating whether or not a pixel is inside a region of interest. The topological maps were previously created with the help of ground-truth masks. Following the combined gradients in a process known as gradient tracking, grouping together pixel that converge to the same point and combining results with the information from the binary mask, precise cell shapes can be recovered.

