<a name="top" />

[**HOME**](Home) » [**Usage**](usage)

# Contents
1. [Feature Extraction Pipeline](#fep) <br />
1.1. [Installation](#fep_inst) <br />
1.2. [Execution](#fep_exec) <br />
1.3. [Arguments](#fep_arg) <br />
1.4. [Output](#fep_out) <br />

2. [Web app](#app) <br />
2.1. [Installation](#app_inst)<br />
2.2. [circular statstics](#app_circular)<br />
2.3. [linear statistics](#app_linear)<br />
2.4. [correlation analysis](#app_correlation)<br />


***

# 1. Feature Extraction Pipeline
<a id=fep></a>

## 1.1. Installation
<a id=fep_inst></a>
### 1.1.1. Automatic installation with [album](https://album.solutions)
This paragraph will be updated shortly.

### 1.1.2. Manual installation
Execute the following steps to manually install the polarityjam feature extraction pipeline:
```
    git clone https://github.com/wgiese/polarityjam # via git or download via browser
    cd polarityjam/polarityjam
    pip install -e polarityjam
```
    
Note: It is strongly recommended to have a working [conda](https://anaconda.com) installation and to operate in an activated environment! 


<a id=fep_exec></a>
## 1.2. Execution
### 1.2.1 Execution within [album](https://album.solutions)
This paragraph will be updated shortly.

### 1.2.2 Manual execution
To start the extraction feature extraction process make sure you followed the [manual installation](#fep_inst) procedure.
Then run `polarityjam` on the comandline to look at the available run modes.
There are 3 options to start a feature extraction process `run`, `run_stack`, and `run_key` which are summarized in the table below.

|mode  |arguments | description|
|-------------|-----------|-----------|
|run| paramfile.yml  <br /> input.tif  <br /> outputpath | Should be used when a single image needs to be processed. |
|run_stack | paramfile.yml  <br /> inputpath  <br /> outputpath  |Should be used when a set of images in a folder needs to be processed|
|run_key | paramfile.yml  <br /> inputpath  <br /> inputkey.csv  <br /> outputpath |Should be used when the images that needs to be processed have a complex folder structure with many subfolders that need to be excluded from the analysis|


<a id=fep_arg></a>
## 1.3 Arguments

### Parameter file
Most important argument to provide for all modes is the `parmeter.yml` file. In this file in the yml format all options can be specified how the feature extraction pipeline shout treat the data and what extraction steps to perform.
The following table lists all options that are available for executing the pipeline:

|parameter  |options | description|
|-------------|-----------|-----------|
|channel_expression_marker| -1,0,1,2| Specifies which channel in the input image(s) holds information about the expression marker. -1 to indicate there is no channel|
|channel_focal_adhesions| -1,0,1,2| Specifies which channel in the input image(s) holds information about the focal adhesions. -1 to indicate there is no channel|
|channel_golgi| -1,0,1,2| Specifies which channel in the input image(s) holds information about the golgi apparatus. -1 to indicate there is no channel|
|channel_junction|  -1,0,1,2| Specifies which channel in the input image(s) holds information about the junction signals. -1 to indicate there is no channel|
|channel_nucleus|  -1,0,1,2| Specifies which channel in the input image(s) holds information about the nucleus. -1 to indicate there is no channel|
|clear_border| true, false| If true, removes any segmentation that is not complete because the cell protrude beyond the edge of the image|
|dpi| 300| Resolution of the plots. Specifies the dots per inch|
|estimated_cell_diameter| 100| The estimated cell diameter of the cells in your input image(s)|
|feature_of_interest| area| Name of the feature for which a neighborhood statistics should be calculated. Any feature can be used here. Look at [the output section](#fep_out) to see all available options |
|graphics_output_format|png, pdf| The output format of the plot figures|
|graphics_width| 7| The width of the output plot figures |
|manually_annotated_mask| string | Polarityjam looks for an available segmentation in the inputpath. This parameter specifies the suffix for manually annotated masks. Usually "_seg.npy" (cellpose default). Leave empty to use default.|
|mask_focal_adhesion| -1 | |
|mask_junction| -1 |  |
|membrane_thickness| 5| Expected membrane thickness. |
|min_cell_size| 50| Minimal expected cell size in pixel. Threshold for the segmentation|
|min_golgi_size| 10|The minimal diameter of the golgi apparatus size. Threshold for the segmentation|
|min_nucleus_size| 10| The minimal diameter of the nucleus size. Threshold for the segmentation |
|outline_width| 2| |
|plot_alignment| true, false| Indicates whether to plot the alignment|
|plot_marker| true, false| Indicates whether to plot the marker|
|plot_polarity| true, false| Indicates whether to plot the polarity information|
|plot_ratio_method| true, false|Indicates whether to plot the ratio|
|plot_cyclic_orientation| true, false|Indicates whether to plot the cyclic orientation|
|show_polarity_angles| true, false|Indicates whether to plot the polarity angles|
|store_segmentation| true, false| If true, stores the cellpose segmentation masks in the inputpath (CAUTION: not in the output path!)|
|use_given_mask| true, false| Indicated whether to use the masks in the inputpath (if any) or not. Default is true|
|use_gpu|true, false| Indicates whether to use the GPU for faster segmentation. Default is false|


An example parameter file can be found [here](https://github.com/wgiese/polarityjam/blob/main/polarityjam/polarityjam/utils/base/parameters.yml).


### Key file
Often, analysts are challenged not only with the problem of actually performing the analysis, but also how and where to store the data.
Iterative acquisition of images as well as various experimental settings sometimes require complex folder structures and naming schema to organize data. Frequently, researchers phase the problem of data being distributed over several physical devices, leaving them with the problem of how to execute a certain tool on a dedicated subset of images. Not often a high amount of time is necessary before the analysis is finally performed. Moreover, performing analysis steps on several experimental conditions often requires repeating the whole pipeline several times to get the desired output. To tackle this problem, polarityjam offers the execution option `run_key` that accepts a csv file describing the storage structures and conditions. To still be able to migrate the data without altering the csv, paths are relative to a given root folder (e.g. `inputpath`). The structure of the csv is given as follows:


|folder_name  |short_name |
|-------------|-----------|
|set_1 | cond_1 |
|set_2 | cond_2 |


Folder structure will also be created in the provided output path. Specify a short_name different to the folder_name to rename each folder. (e.g. folder set_1 will be named cond_1 in the output path)

*CAUTION: Using OS specific paths here might hurt reproducibility! (e.g. windows paths are different than unix paths!)*


<a id=fep_out></a>
## 1.4 Output
The feature extraction process provides various outputs, depended on the parameter file given. In general, generated output can be differentiated in the two categories a) features, and b) visualization.
Beside the features and visualization, Polarityjam always provides a log file right under your outputpath. The file is always named `run_Y|M|D_H-M-S.log` (e.g. run_20220605_16-25-21.log). In this file you find all output the feature extraction process omits to the commandline. Additionally, in the same folder you find a yml file containing all parameters used for the analysis (also, those you did not specify directly). Suffix of the filename is `_param.yml`. This allows you to fully reproduce your analysis at a later time-point.
 In the following all outputs will be explained based on the [example data](https://github.com/wgiese/polarityjam/raw/main/polarityjam/polarityjam/test/resources/data.zip) given in the polarityjam repository. 

### Features & Logs

The following table gives an overview of all available features with an explanation(depending on your image an parameter configuration the number of features you get might vary).

| feature | Explanation |
|---------|-------------|
|filename | The filename where the cell was found. |
| label | The cellpose segmentation label of the particular cell. |
| X_cell | The X coordinate of the center of the cell. |
| Y_cell | The Y coordinate of the center of the cell. |
| shape_orientation | Long axis of ellipsoid fit of the cell. |
| flow_shape_alignment |  |
| major_axis_length | Length of the major axis of the cell. |
| minor_axis_length | Length of the minor axis of the cell. |
| eccentricity | Value for the elongation of the cell. Between 0 and 1, where 0 correspond to a perfect cicular cell and 1 for a strongly elongated cell. |
| major_to_minor_ratio | Ratio between the major and the minor axis of the cell. |
| area | The area of the cell. |
| perimeter | The primeter of the cell.|
| n_neighbors | The absolut number of neighbors of the cell. |
| X_nuc | X position of the cell nucleus. |
| Y_nuc | Y position of the cell nucleus. |
| shape_orientation_nuc | Long axis of ellipsoid fit of the nucleus. |
| flow_shape_alignment_nuc | |
| major_axis_length_nuc | The length of the major axis of the nucleus. |
| minor_axis_length_nuc | The length of the minor axis of the nucleus. |
| eccentricity_nuc | Value for the elongation of the nucleus. Between 0 and 1, where 0 correspond to a perfect cicular nucleus and 1 for a strongly elongated nucleus. |
| major_to_minor_ratio_nuc | Ratio between the major and the minor axis of the nucleus. |
| mean_expression | Mean expression of the channel with the marker. |
| sum_expression | The absolut sum of the expression of the marker. |
| X_weighted |  |
| Y_weighted | |
| maker_vec_norm | |
| marker_polarity_rad |  Intrinsic asymmetry of the cell.|
| marker_polarity_deg | Intrinsic asymmetry of the cell. |
| mean_expression_mem | Mean membrane expression. |
| sum_expression_mem | The absolut sum of the membrane expression. |
| mean_expression_nuc | The mean expression of the nucleus. |
| sum_expression_nuc | The absolut sum of the nucleus expression. |
| mean_expression_cyt | The mean expression of the cell cytosol. |
| sum_expression_cyt | The absolut sum of the cell cytosol expression. |
| X_golgi | The X coordinate of the center of the golgi aparatus. |
| Y_golgi | The Y coordinate of the center of the golgi aparatus. |
| distance	| |
| vec_X	 | |
| vec_Y	 | |
| angle_rad	 | |
| flow_alignment | |
| angle_deg | |
| morans_i | Image correlation analysis. |
| morans_p_norm | P-norm of the correlation analysis. |
| mean_dif_1st_neighbors | Mean difference to all first neighbors. |
| median_dif_1st_neighbors | Median difference to all first neighbors. |
| stddev_dif_1st_neighbors | Standard derivation of the difference to all first neighbors.|
| range_dif_1st_neighbors | Maximal range of difference to all first neighbors. |
| mean_dif_2nd_neighbors | Mean difference to all second neighbors. |
| median_dif_2nd_neighbors | Median difference to all second neighbors.|
| stddev_dif_2nd_neighbors | Standard derivation of the difference to all second neighbors.|
| range_dif_2nd_neighbors  | Maximal range of difference to all second neighbors. |


### Visualizations & Plots








