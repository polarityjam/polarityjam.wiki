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
   2.2. [circular statistics](#app_circular)<br />
   2.3. [linear statistics](#app_linear)<br />
   2.4. [correlation analysis](#app_correlation)<br />

***

# 1. Feature Extraction Pipeline

<a id=fep></a>
The feature extraction pipeline is the process of extracting all relevant features from all input images. The result
will always be a csv file containing for each image its individual cells as rows and their corresponding feature values
as columns. Additionally, plots will be created. Depending on the run configuration these visualizations can be used for
quality control but might also be suitable for a publication. Look at the [Output](#fep_out) section to get to know
more.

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

It is strongly recommended to have a working [conda](https://anaconda.com) installation and to operate in an activated
environment!

*Note: If you have already installed the web-app we recommend to use the environment created during installation!*

<a id=fep_exec></a>

## 1.2. Execution

### 1.2.1 Execution within [album](https://album.solutions)

This paragraph will be updated shortly.

### 1.2.2 Manual execution

To start the extraction feature extraction process make sure you followed the [manual installation](#fep_inst)
procedure.
Then run `polarityjam` on the comandline to look at the available run modes.
There are 3 options to start a feature extraction process `run`, `run_stack`, and `run_key` which are summarized in the
table below.

| mode      | arguments                                                               | description                                                                                                                                               |
|-----------|-------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| run       | paramfile.yml  <br /> input.tif  <br /> outputpath                      | Should be used when a single image needs to be processed.                                                                                                 |
| run_stack | paramfile.yml  <br /> inputpath  <br /> outputpath                      | Should be used when a set of images in a folder needs to be processed                                                                                     |
| run_key   | paramfile.yml  <br /> inputpath  <br /> inputkey.csv  <br /> outputpath | Should be used when the images that needs to be processed have a complex folder structure with many subfolders that need to be excluded from the analysis |

<a id=fep_arg></a>

## 1.3 Arguments

### Parameter file

Most important argument to provide for all modes is the `parmeter.yml` file. In this file in the yml format all options
can be specified how the feature extraction pipeline shout treat the data and what extraction steps to perform.
The following table lists all options that are available for executing the pipeline:

| parameter                 | category | options            | description                                                                                                                                                                                             |
|---------------------------|----------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| channel_expression_marker | input    | -1,0,1,2           | Specifies which channel in the input image(s) holds information about the expression marker. -1 to indicate there is no channel.                                                                        |
| channel_organelle         | input    | -1,0,1,2           | Specifies which channel in the input image(s) holds information about the organelle (e.g golgi apparatus). -1 to indicate there is no channel.                                                          |
| channel_junction          | input    | -1,0,1,2           | Specifies which channel in the input image(s) holds information about the junction signals. -1 to indicate there is no channel.                                                                         |
| channel_nucleus           | input    | -1,0,1,2           | Specifies which channel in the input image(s) holds information about the nucleus. -1 to indicate there is no channel.                                                                                  |
| clear_border              | analysis | true, false        | If true, removes any segmentation that is not complete because the cell protrude beyond the edge of the image.                                                                                          |
| estimated_cell_diameter   | analysis | integer            | The estimated cell diameter of the cells in your input image(s). Default 100.                                                                                                                           |
| feature_of_interest       | analysis | area               | Name of the feature for which a neighborhood statistics should be calculated. Any feature can be used here. Look at [the output section](#fep_out) to see all available options .                       |
| manually_annotated_mask   | analysis | string             | Polarityjam looks for an available segmentation in the input path. This parameter specifies the suffix for manually annotated masks. Usually "_seg.npy" (cellpose default). Leave empty to use default. |
| membrane_thickness        | analysis | 5                  | Expected membrane thickness.                                                                                                                                                                            |
| min_cell_size             | analysis | 50                 | Minimal expected cell size in pixel. Threshold value for the analysis. Cells with a smaller value will be excluded from the analysis.                                                                   |
| min_organelle_size        | analysis | 10                 | The minimal diameter of the organelle. Threshold value for the analysis. Cells with an organelle with a smaller value will be excluded from the analysis.                                               | 
| min_nucleus_size          | analysis | 10                 | The minimal diameter of the nucleus size. Threshold value for the analysis. Cells with a nucleus with a smaller value will be excluded from the analysis.                                               |
| use_given_mask            | analysis | true, false        | Indicated whether to use the masks in the input path (if any) or not. Default is true.                                                                                                                  |
| use_gpu                   | analysis | true, false        | Indicates whether to use the GPU for faster segmentation. Default is false.                                                                                                                             |
| graphics_output_format    | plot     | png, pdf, svg, tif | The output format of the plot figures. Several can be specified. Default is png and pdf.                                                                                                                |
| graphics_width            | plot     | integer            | The width of the output plot figures. Default 5.                                                                                                                                                        |
| dpi                       | plot     | integer            | Resolution of the plots. Specifies the dots per inch. Default is 300.                                                                                                                                   |
| graphics_height           | plot     | integer            | The width of the output plot figures. Default 5.                                                                                                                                                        |
| outline_width             | plot     | integer            | Outline width of a cell. Default 2.                                                                                                                                                                     |
| plot_alignment            | plot     | true, false        | Indicates whether to perform the alignment plot.                                                                                                                                                        |
| plot_marker               | plot     | true, false        | Indicates whether to perform the marker polarity plot.                                                                                                                                                  |
| plot_organelle_polarity   | plot     | true, false        | Indicates whether to perform the organelle polarity plot.                                                                                                                                               |
| plot_junctions            | plot     | true, false        | Indicates whether to perform the junction polarity plot.                                                                                                                                                |
| show_polarity_angles      | plot     | true, false        | Indicates whether to additionally add the polarity angles to the polarity plots.                                                                                                                        |
| plot_ratio_method         | plot     | true, false        | Indicates whether to perform the ratio plot.                                                                                                                                                            |
| plot_cyclic_orientation   | plot     | true, false        | Indicates whether to perform the cyclic orientation plot.                                                                                                                                               |
| store_segmentation        | output   | true, false        | If true, stores the cellpose segmentation masks in the input path (CAUTION: not in the output path!).                                                                                                   |

An example parameter file can be
found [here](https://github.com/wgiese/polarityjam/blob/main/polarityjam/polarityjam/utils/base/parameters.yml).

### Key file

Often, analysts are challenged not only with the problem of actually performing the analysis, but also how and where to
store the data.
Iterative acquisition of images as well as various experimental settings sometimes require complex folder structures and
naming schema to organize data. Frequently, researchers phase the problem of data being distributed over several
physical devices, leaving them with the problem of how to execute a certain tool on a dedicated subset of images. Not
often a high amount of time is necessary before the analysis is finally performed. Moreover, performing analysis steps
on several experimental conditions often requires repeating the whole pipeline several times to get the desired output.
To tackle this problem, polarityjam offers the execution option `run_key` that accepts a csv file describing the storage
structures and conditions. To still be able to migrate the data without altering the csv, paths are relative to a given
root folder (e.g. `inputpath`). The structure of the csv is given as follows:

| folder_name | short_name |
|-------------|------------|
| set_1       | cond_1     |
| set_2       | cond_2     |

Folder structure will also be created in the provided output path. Specify a short_name different to the folder_name to
rename each folder. (e.g. folder set_1 will be named cond_1 in the output path)

*CAUTION: Using OS specific paths here might hurt reproducibility! (e.g. windows paths are different than unix paths!)*

<a id=fep_out></a>

## 1.4 Output

The feature extraction process provides various outputs, depended on the parameter file given. In general, generated
output can be differentiated in the two categories a) features, and b) visualization.
Beside the features and visualization, Polarityjam always provides a log file right under your outputpath. The file is
always named `run_Y|M|D_H-M-S.log` (e.g. run_20220605_16-25-21.log). In this file you find all output the feature
extraction process omits to the commandline. Additionally, in the same folder you find a yml file containing all
parameters used for the analysis (also, those you did not specify directly). Suffix of the filename is `_param.yml`.
This allows you to fully reproduce your analysis at a later time-point.
In the following all outputs will be explained based on
the [example data](https://github.com/wgiese/polarityjam/raw/main/polarityjam/polarityjam/test/resources/data.zip) given
in the polarityjam repository.

### Features

The following table gives an overview of all available features with an explanation and an example output (depending on
your image an parameter configuration the number of features you get might vary). The features can be structured in
several categories:

| Category                                                                                                                       | Configuration                   | Explanation                                                                                                                                                        | 
|--------------------------------------------------------------------------------------------------------------------------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| single cell features                                                                                                           | always                          | The general features extracted from the image.                                                                                                                     |
| nucleus features*                                                                                                              | nucleus channel given           | All features belonging to the nucleus of the cell.                                                                                                                 |
| organelle features*                                                                                                            | organelle channel given         | All features belonging to the organelle of a cell.                                                                                                                 |
| junction features*                                                                                                             | junction channel given          | All features belonging to the junctions of a cell                                                                                                                  |
| marker features* <ul><li>marker membrane features*</li><li>marker nucleus features*</li><li>marker cytosol features*</li></ul> | expression marker channel given | All features belonging to the expression marker. If a nucleus channel is given, marker nucleus features and marker cytosol features are automatically appended.    |
| neighborhood features                                                                                                          | always                          | Statistical properties of a feature of interest (FOI) specified. Includes neighborhood statistics. Feature of Interest (FOI) must be specified. Default is "area". |
| group features                                                                                                                 | always                          | Group properties. Image wise. Includes Morans I correlation analysis. Feature of interest (FOI) must be specified.                                                 |

*Features highlighted with a \* are optional.*

#### Single cell features

| Featue                   | Explanation                                                                                                                               | Example Value |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| filename                  | The filename where the cell was found.                                                                                                    | filename      |
| label                     | The cellpose segmentation label of the particular cell.                                                                                   | 17            |
| cell_X                    | The X coordinate of the center of the cell.                                                                                               | 68            |
| cell_Y                    | The Y coordinate of the center of the cell.                                                                                               | 804           |
| cell_shape_orientation    | Long axis of ellipsoid fit of the cell.                                                                                                   | 2.525         |
| cell_major_axis_length    | Length of the major axis of the cell.                                                                                                     | 114.165       |
| cell_minor_axis_length    | Length of the minor axis of the cell.                                                                                                     | 69.79         |
| cell_eccentricity         | Value for the elongation of the cell. Between 0 and 1, where 0 correspond to a perfect circular cell and 1 for a strongly elongated cell. | 0.791         |
| cell_major_to_minor_ratio | Ratio between the major and the minor axis of the cell.                                                                                   | 1.635         |
| cell_area                 | The area of the cell.                                                                                                                     | 6752          |
| cell_perimeter            | The perimeter of the cell.                                                                                                                | 362.450       |

#### Nucleus features

| Feature                          | Explanation                                                                                                                                       | Example Value |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| nuc_X                            | X position of the cell nucleus.                                                                                                                   | 60            |
| nuc_Y                            | Y position of the cell nucleus.                                                                                                                   | 800           |
| nuc_displacement_orientation_rad | The displacement orientation of the nucleus from the center of the cell in rad                                                                    | 5.738         |
| nuc_displacement_orientation_deg | The displacement orientation of the nucleus from the center of the cell in deg                                                                    | 328.766       |
| nuc_shape_orientation            | Long axis of ellipsoid fit of the nucleus.                                                                                                        | 2.693         |
| nuc_major_axis_length            | The length of the major axis of the nucleus.                                                                                                      | 40.76         |
| nuc_minor_axis_length            | The length of the minor axis of the nucleus.                                                                                                      | 25.06         |
| nuc_area                         | The area of the nucleus.                                                                                                                          | 894           |
| nuc_perimeter_nuc                | The perimeter of the nucleus.                                                                                                                     | 115.84        |
| nuc_eccentricity                 | Value for the elongation of the nucleus. Between 0 and 1, where 0 correspond to a perfect cicular nucleus and 1 for a strongly elongated nucleus. | 0.789         |
| nuc_major_to_minor_ratio         | Ratio between the major and the minor axis of the nucleus.                                                                                        | 1.626         |

#### Organelle features

| Feature                   | Explanation                                            | Example Value |
|---------------------------|--------------------------------------------------------|---------------|
| organelle_X_golgi         | The X coordinate of the center of the cell organelle.  | 80            |
| organelle_Y_golgi         | The Y coordinate of the center of the cell organelle.  | 803           |
| organelle_distance        | Distance from cell organelle to the nucleus.           | 20.51         |
| organelle_orientation_rad | The orientation in rad of the organelle to the nucleus | 2.74          |
| organelle_orientation_deg | The orientation in deg of the organelle to the nucleus | 157.18        |

#### Marker features

| Feature                    | Explanation                                              | Example Value |
|----------------------------|----------------------------------------------------------|---------------|
| marker_mean_expr           | Mean expression of the channel with the marker.          | 175           |
| marker_sum_expr            | The absolute sum of the expression of the marker.        | 1181935       |
| marker_centroid_X          | The X coordinate of the center of the marker expression. | 167.852       |
| marker_centroid_Y          | The Y coordinate of the center of the marker expression. | 847.783       |
| marker_polarity_rad        | Intrinsic asymmetry of the cell.                         | 4.36          |
| marker_polarity_deg        | Intrinsic asymmetry of the cell.                         | 250.04        |
| marker_mean_expression_mem | Mean membrane expression.                                | 12.75         |
| marker_sum_expression_mem  | The absolut sum of the membrane expression.              | 85144         |
| marker_mean_expression_nuc | The mean expression of the nucleus.                      | 6.210         |
| marker_sum_expression_nuc  | The absolut sum of the nucleus expression.               | 22431         |
| marker_mean_expression_cyt | The mean expression of the cell cytosol.                 | 8.704         |
| marker_sum_expression_cyt  | The absolut sum of the cell cytosol expression.          | 345248        |

#### Junction features

| Feature                               | Explanation                                                   | Example Value |
|---------------------------------------|---------------------------------------------------------------|---------------|
| junction_centroid_X                   | The X coordinate of the center of the junction expression.    | 54            |
| junction_centroid_Y                   | The Y coordinate of the center of the junction expression.    | 724           |
| junction_perimeter                    | The perimeter of the junction area.                           | 722           |
| junction_protein_area                 | The area with junction protein expression.                    | 1969          |
| junction_mean_intensity               | The mean junction intensity value.                            | 336           |
| junction_protein_intensity            | The mean protein intensity by area.                           | 1088154       |
| junction_interface_occupancy          | The  ratio between junction area and junction protein area.   | 0.608         |
| junction_intensity_per_interface_area | tba                                                           | 336.057       |
| junction_cluster_density              | ratio of junction protein intensity and junction protein area | 552.643       |

#### Neighborhood features

| Feature                  | Explanation                                                                               | Example Value |
|--------------------------|-------------------------------------------------------------------------------------------|---------------|
| neighbors_cell           | The absolut number of neighbors of the cell.                                              | 3             |
| neighbors_mean_dif_1st   | Mean difference of the feature of interest to all first neighbors.                        | 38.667        |
| neighbors_median_dif_1st | Median difference of the feature of interest to all first neighbors.                      | 40            |
| neighbors_stddev_dif_1st | Standard derivation of the difference of the feature of interest to all first neighbors.  | 17.988        |
| neighbors_range_dif_1st  | Maximal range of difference of the feature of interest to all first neighbors.            | 44            |
| neighbors_mean_dif_2nd   | Mean difference of the feature of interest to all second neighbors.                       | 263.25        |
| neighbors_median_dif_2nd | Median difference of the feature of interest to all second neighbors.                     | 206.5         |
| neighbors_stddev_dif_2nd | Standard derivation of the difference of the feature of interest to all second neighbors. | 275.656       |
| neighbors_range_dif_2nd  | Maximal range of difference of the feature of interest to all second neighbors.           | 670           |

### Group features

| Feature        | Explanation                          | Example Value |
|----------------|--------------------------------------|---------------|
| morans_i       | Statistical correlation analysis     | 0.118         |
| morans_p_norm  | P-norm of the correlation analysis.  | 0.025         |

### Visualizations & Plots

Polarityjam optionally plots some of the features mentioned above for all cells. All plots are optionally. If the plots
are not needed we recommend to disable plotting in the paramters file to speed up calculation time. The following
visualizations can be generated:

- cellpose segmentation
- cell elongation
- organelle polarity
- ratio method
- marker expression
- marker polarity

#### Cellpose Segmentation

Segmentation of input image(s) are done with [cellpose](https://github.com/MouseLand/cellpose). Quality control of the
segmentation output is a crucial step for later downstream analysis. For that purpose the feature extraction pipeline
creates for every input image a plot showing the given channel configuration and the corresponding segmentation. An
example can be seen below. Here, first image (from left to right) is the junction channel, second the nuclei channel,
and third the segmentation mask.

![060721_EGM2_18dyn_02_cellpose_seg](https://user-images.githubusercontent.com/18146565/176629924-c6049265-8224-43e2-bbfa-4fe85a8c26c8.png)

#### Elongation

This plot shows the elongation of each cell and its corresponding nucleus in an input image. The color ranging from blue
to red giving a visual impression of the eccentricity. Coming from mathematics, eccentricity actually is a non-negative
real number that uniquely characterizes the shape of a conic section. Since cells are closed and always form at most an
ellipse the value can never be larger than or equal to 1. Hence, the eccentricity here is a value ranging from 0 (here:
blue) to close to 1 (here: red).

![060721_EGM2_18dyn_02_eccentricity](https://user-images.githubusercontent.com/18146565/176629964-170b7c68-1c8e-4396-8e52-381967084d29.png)

#### Organelle polarity

If a golgi channel is present in the input images the organelle polarity plot can be enabled. From the vector between
the position of the center of the golgi apparatus and the position of the center of the nucleus a polarity angle can be
calculated. This angle has the value 0 if nucleus and golgi apparatus both lie on the same height of the horizontal axis
and the nuclei is positioned to the left of the golgi apparatus. In the other case, when the nuclei is positioned to the
right, the angle becomes 180°. The vector is depicted in white, the nucleus contour in blue and the golgi area in red.
Additionally, a color gradient transparently tints the cells based on their organelle polarity angle.

![060721_EGM2_18dyn_02_nuclei_organelle_vector](https://user-images.githubusercontent.com/18146565/176630086-7d28c1ec-ce72-4d84-a662-531b9d1fea06.png)

#### Ratio method

TBA

![060721_EGM2_18dyn_02_ratio_method](https://user-images.githubusercontent.com/18146565/176630142-db4e82ef-974e-407e-9961-3645ff26552f.png)

#### Cell shape and nuclei shape orientation

The shape and nuclei orientation plot shows the angle that spans between the horizontal axis of the cell to the major
axis of the cell, where an angle of 0 means the major axis of the cell is perfectly horizontal. Because a cell has no
head and tail the angle can only span from 0° to maximal 180°. For visual aid, a color gradient colors the cell based on
the value of its orientation.

![060721_EGM2_18dyn_02_shape_orientation](https://user-images.githubusercontent.com/18146565/176630233-03e3118f-4849-4f1a-a526-d91f117f29ab.png)

#### Marker expression

If a channel for the marker expression is given, the intensity of that channel can be visualized in each cell. This is
shown in the following plot in the first image. Additionally, the mean intensity of the junctions are visualized in the
second image. This graphical representation highly depends on the parameter "membrane thickness" which should be set
appropriately. The mean intensity of the nucleus is shown in the third image and is only present if a nucleus channel is
provided.

![060721_EGM2_18dyn_02_marker_expression](https://user-images.githubusercontent.com/18146565/176630363-13e47f76-0614-40fa-808a-625344664328.png)

#### Marker polarity

The marker polarity shows the polarity for each cell for the marker expression. The angle between the center of the cell
(green dot) and the weighted center of the marker channel of the cell (red dot) span a vector that is shown as a white
arrow. Again, this angle has a value of 0 if the weighted marker center is positioned on the same horizontal height
and to the right of the center of the cell. The value takes 180 if the weighted marker center is position to the left,
but still on the same horizontal axis.

![060721_EGM2_18dyn_02_marker_polarity](https://user-images.githubusercontent.com/18146565/176630425-17d89495-c2bf-4c3f-9d66-a250cf3ea8e6.png)

#### Junction polarity

The same analysis as has been done for the marker polarity with the marker channel can be done with the junction
channel. Again, the angle between center of the cell and the weighted center of
the junction channel can be calculated. The result can be visualized in the same way as before and is shown in the image
below.

![060721_EGM2_18dyn_02_junction_polarity](https://user-images.githubusercontent.com/18146565/177781510-921f9c80-a506-4b1e-a434-bc05e3b07cad.png)

# 2. Web app

<a id=app></a>

The R-shiny web app further analyses the results of the feature extraction process in the browser. There are several
statistics available which parameters can be adapted during runtime to immediately observe the change in the
corresponding visualization. Thus, Exploring the data and relieving interesting patterns is heavily facilitated.
To get to know more about the statics jump to [circular statistics](#app_circular) and continue reading or visit
the [method](#method) section.

## 2.1. Installation

<a id=app_inst></a>

### 2.1.1. Automatic installation with [album](https://album.solutions)

This paragraph will be updated shortly.

### 2.1.2. Manual installation

Make sure you have [anaconda](https://www.anaconda.com/) installed.

Clone the repository and then execute the following steps on the commandline:

```commandline
cd polarityjam
conda env create -f polarityjam.yml
conda activate polarityjam
Rscript app/app.R
```

Open the browser in the URL given in the output of the R-shiny call. (Usually smth. like `http://127.0.0.1:6660`)

## 2.2. circular statistics

<a id=app_circular></a>
This paragraph will be updated shortly.

## 2.3. linear statistics

<a id=app_linear></a>
This paragraph will be updated shortly.

## 2.4 correlation analysis

<a id=app_correlation></a>
This paragraph will be updated shortly.
