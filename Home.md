<!-- vscode-markdown-toc -->
* [Usage](#Usage)
* [Operation](#Operation)
	* [Standalone or as a Plugin](#StandaloneorasaPlugin)
	* [DataCubeServer](#DataCubeServer)

<!-- vscode-markdown-toc-config
	numbering=false
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->
# Introduction
## <a name='Usage'></a>Usage

CNES DataCube is a javascript application to explore data cubes with two positional dimensions and one spectral dimension. 
Its main functionalities are :
- a Slider to view each spectral picture of the cube with different color gradients
- a Spectrum graph to visualize the value of selected pixel though each slide
- an Histogram to select the pixel values to focus on and adjust the color gradients accordingly
- a Metadata bloc to display the file informations

| ![Screenshot of the home page in DataCube ](https://github.com/MizarWeb/DataCube/wiki/images/home.png) | 
|:--:| 
| _Screenshot of the home page in DataCube_ |

## <a name='Operation'></a>Operation

### <a name='StandaloneorasaPlugin'></a>Standalone or as a Plugin

DataCube is a javascript application that can be used as a standalone app (see image herein before) or as a plugin in [MizarWidget](https://github.com/MizarWeb/MizarWidget).  

| ![DataCube button available when DataCube is installed as a plugin in MizarWidget](https://github.com/MizarWeb/DataCube/wiki/images/DC_plugin_MizarWidget.png)| 
|:--:| 
| _Screenshot MizarWidget with DataCube installed as a plugin_ |

### <a name='DataCubeServer'></a>DataCubeServer

DataCube needs another application that reads the cube files and returns the cube data in json following the DataCube [API](https://github.com/MizarWeb/DataCube/wiki/API-server-documentation).

An example of such an application that works with Fits ant NetCDF files is provided with the project [DataCubeServer](https://github.com/MizarWeb/DataCubeServer). 

| ![DataCube operation with DataCubeServer](https://github.com/MizarWeb/DataCube/wiki/images/DatacubeServer_en.png)| 
|:--:| 
|  _DataCube operation with DataCubeServer_ |

1. The user loads the DataCube url in his web browser.
1. The server returns the DataCube app as a javascript file.
1. The DataCube apps is executed in the web browser. The user select a cube to display in with the search functionality. 
1. DataCube sends a request to the DataCubeServer asking for the cube information.
1. DataCubeServer reads the file 
1. DataCubeServer formats the file information in json following the DataCube API.
1. DataCube displays the cube data in the web browser.


