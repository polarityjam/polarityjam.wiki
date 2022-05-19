<a name="top" />

[**HOME**](Home) » [**Usage**](usage)

# Contents
1. [Feature Extraction Pipeline](#fep) <br />
1.1. [Installation](#fep_inst) <br />
1.2. [Execution](#fep_exec) <br />
1.3. [Arguments](#fep_arg) <br />

2. [Web app](#app) <br />
2.1. [Installation](#app_inst)<br />
2.2. [circular statstics](#app_circular)<br />
2.3. [correlation analysis](#app_correlation)<br />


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





