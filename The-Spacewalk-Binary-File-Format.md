## 1. Overview
The Spacewalk binary file format (.swb) is an extensible format for the visualization of 3D genomic data with the 
[Spacewalk visualization tool](https://github.com/igvteam/spacewalk?tab=readme-ov-file#readme). The file stores spatial data associated with genomic regions from one or more 
experiments or ensembles. Each experiment has spatial data for multiple traces. Optionally, other attributes/data can be 
stored in the file. Typical datasets include super-resolution chromatin tracing data and genomic simulation data. 

## 2. File Structure and Organization
The Spacewalk binary file format is based on the Hierarchical Data Format [HDF5](https://www.hdfgroup.org/solutions/hdf5). Key HDF5 concepts used in the .swb format are:
- **Group**: The HDF5 analog to a directory or folder of a file system.
- **Dataset**: An M by N array that stores a particular chunk data in the file.
- **Attributes**: A property of groups and datasets that enables optional storage of associated metadata as key/value pairs.

Note that since the .swb format is a valid HDF5 file, the contents of a file can be examined by any general HDF5 viewer, 
such as [myHDF5](https://myhdf5.hdfgroup.org/).

The following schematic shows the groups that make up the .swb file format.

![All Groups](img/groups.jpg)  

At the top level of the hierarchy are (1) a header group that contains global metadata for the file, 
and (2) one or more groups that contain the data for one or more ensembles or experiments.
1) The **header group** must be named `header`. Its attribute property must have the following key value pairs of required 
metadata

| Key       | Value                           |
|-----------|---------------------------------|
| format    | "swb"                           |
| genome    | A valid genimd id. e.g., "hg19" |
| pointtype | "SINGLE_POINT" or "MULTI_POINT" |

The format allows other key/value pairs to be present in the header, but the Spacewalk application will ignore them.  

2) Each **ensemble group** contains the data for a single experiment or ensemble. The groups must have unique names, but they can be any string except "header". In the schematic above, they are named `e_0`, `e_1`, etc. Each group has an optional attribute:

| Key  | Value                                                                                                                                                                                                          |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name | The name can be any string. If no name is provided <br/>the ensemble group name will be used instead. <br/>The Spacewalk application uses this name to list <br/>the available ensembles if there is more than one. |

The ensemble group is parent to two child groups named `genomic_position` and `spatial_position`.  

### Genomic Position  
The `genomic_position` group stores information about the genomic regions. It contains a single dataset named `regions`
which is a two-dimensional array. Each row is a genomic region and has three elements: 
* chromosome name (string), 
* genomic region start (integer representing genomic coordinates in bp), and 
* genomic region end (integer representing genomic coordinates bp). 

The regions must be sorted by genomic region start. Here is an example `regions` dataset:

![Regions Dataset](img/regions.jpg)

### Spatial Position 
The `spatial_position` group contains XYZ datasets associated with the genomic regions in the `regions` dataset. 
Depending on the type of experiment a .swb file is derived from, each genomic region in a `regions` dataset will have either 
a single XYZ point associated with it or a cluster of XYZ points associated with it. The `pointtype` attribute 
in the `header` group specifies "SINGLE_POINT" or "MULTI_POINT" accordingly.

#### Single Point
For a "SINGLE_POINT" file, the `spatial_position` group contains one XYZ dataset per trace. 
The datasets are named **t** followed by an underscore (**_**) followed by an integer number that indicates the trace 
number. The first trace dataset is named `t_0` and subsequent traces are `t_1`, `t_2`, etc. Each dataset establishes 
a one-to-one correspondence between one genomic region and one XYZ point. The number of points must be the same as the number of regions.

The following figure shows an example file format diagram on the left and a screenshot of a Spacewalk ball-and-stick rendering of a 
**SINGLE_POINT** file on the right. Each ball represents the point for a region; the balls are connected by sticks to indicate the order of the regions.

_Click the file format diagram for a larger view. Click the Spacewalk rendering screenshot for a live, interactive session 
with the app._

<table>
  <tr>
    <td><a href="img/hdf5-structure-ball-stick.png" target="_blank"><img src="img/hdf5-structure-ball-stick-thumbnail.jpg" alt="Single Centroid Spatial Data Type" style="width:auto;"/></a></td>
    <td><a href="https://tinyurl.com/26nef3oj" target="_blank"><img src="img/ball-stick-rendering-thumbnail.jpg" alt="Ball & Stick Rendering" style="width:auto;"/></a></td>
  </tr>
</table>

The following schematic illustrates the association between the row 1 of the `regions` dataset and row 1 of each single-point XYZ trace dataset:

![Genomic Extent - XYZ Association - Single Point ](img/region-xyz-single-point.jpg)

An example single_point file loaded into the HDF5 file viewer: [myHDF5](https://myhdf5.hdfgroup.org/view?url=https%3A%2F%2Fgithub.com%2Fturner%2Fsw2swb%2Fblob%2F90905f4026458169e40dbe315e0b17b47f9a23fd%2Fball-and-stick.swb)

#### Multi Point

For a  **MULTI_POINT** file, the `spatial_position` group contains multiple XYZ datasets per trace. The traces are 
represented as groups named **t** followed by an underscore (**_**) followed by an integer number that indicates the 
trace number. The first trace group is named `t_0` and subsequent traces are `t_1`, `t_2`, etc. Each trace group 
contains a collection of datasets where each dataset contains a cluster of XYZ locations associated with a single genomic 
region in the `regions` dataset. The dataset name associates the cluster with the corresponding genomic region. 
The dataset `r_0` contains the cluster of points for the region in the row 0 of the regions dataset, `r_1` contains 
the cluster of points for the region in the row 1, etc. Note that it is not required to specify a point cluster dataset for every region in the `regions` dataset.

The following figure shows an example file format diagram on the left and a screenshot of a Spacewalk point-cloud rendering of a 
multi point file on the right. Each colored cluster of XYZ points corresponds to a different genomic region.

_Click the file format diagram for a larger view. Click the Spacewalk rendering screenshot for a live, interactive session with the app._

<table>
  <tr>
    <td><a href="img/hdf5-structure-pointcloud.png" target="_blank"><img src="img/hdf5-structure-pointcloud-thumbnail.jpg" alt="Single Centroid Spatial Data Type" style="width:auto;"/></a></td>
    <td><a href="https://tinyurl.com/29nce5ds" target="_blank"><img src="img/pointcloud-rendering-thumbnail.jpg" alt="Ball & Stick Rendering" style="width:auto;"/></a></td>
  </tr>
</table>

The following schematic illustrates the association between row 3 of the `regions` dataset and the XYZ dataset of points named `r_3` in the trace group `t_1`. Note that in this example, trace 1 does not have any points that correspond to region 2.

![Genomic Extent - XYZ Association - Multi Point ](img/region-xyz-multi-point.jpg)

An example multi_point file loaded into the HDF5 file viewer: [myHDF5](https://myhdf5.hdfgroup.org/view?url=https%3A%2F%2Fgithub.com%2Fturner%2Fsw2swb%2Fblob%2F90905f4026458169e40dbe315e0b17b47f9a23fd%2Fpointcloud-missing-genomic-regions.swb)
