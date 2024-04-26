### 1. Overview
The Spacewalk binary file format (.swb) is an extensible format for the visualization of 3D genomic data with the 
[Spacewalk visualization tool](https://github.com/igvteam/spacewalk?tab=readme-ov-file#readme). The file stores spatial data associated with genomic regions from one or more 
experiments or ensembles. Each experiment has spatial data for multiple traces. Optionally, other attributes/data can be 
stored in the file. Typical datasets include super-resolution chromatin tracing data and genomic simulation data. 

### 2. File Structure and Organization
The Spacewalk binary file format is based on [HDF5](https://www.hdfgroup.org/solutions/hdf5) (The Hierarchical Data Format). HDF5 is a hierarchical format. Key HDF5 concepts are:
- **Group**: The HDF5 analog to a directory of a file system (or folder of a graphical user interface).
- **Dataset**: An M by N array that stores a particular chunk data in the file.
- **Attributes**: A property of groups and datasets that enables optional storage of associated metadata as key/value pairs.

Note that since the .swb format is a valid HDF5 file, the contents of a file can be examined by any general HDF5 viewer, 
such as [myHDF5](https://myhdf5.hdfgroup.org/).

Figure 1 shows the groups that make up the .swb file format.

![All Groups](img/groups.jpg)  
<p style="text-align: center;">
Figure 1
</p>

At the top level of the hierarchy are (1) a header group that contains global metadata for the file, 
and (2) one or more groups that contain the data for one or more ensembles or experiments.
1) The header group must be named **header**. It's attribute property must the following key value pairs of required 
metadata

| Key       | Value                           |
|-----------|---------------------------------|
| format    | "swb"                           |
| genome    | A valid genimd id. e.g., "hg19" |
| pointtype | "SINGLE_POINT" or "MULTI_POINT" |

The format allows other key/value pairs to be present in the header, but the Spacewalk application will ignore them.  

2) Each ensemble group contains the data for a single experiment or ensemble. The group names can be any string but must 
not be named header. In Figure 1, they are named e_0, e_1, etc.

Each group has an optional attribute:

| Key  | Value                           |
|------|---------------------------------|
| name | The name can be any string. The Spacewalk application uses <br/>this name to list the available ensembles if there is more than one.                          |

The ensemble group is parent to two child groups named **genomic_position** and **spatial_position**.  

#### Genomic Position  
The genomic position group stores information about the genomic regions. It contains a single dataset named 'regions'
which is a two-dimensional array. Each row is a **genomic region** and has three elements: the chromosome name, the start
of the genomic region in genomic coordinates (bp), and the end of the genomic region (bp). The regions must be sorted by
region start. Here is an example 'regions' dataset:

![Regions Dataset](img/regions.jpg)

#### Spatial Position 
The spatial_position group contains XYZ datasets associated with the genomic regions in the 'regions' dataset. 
Depending on the type of experiment a .swb file is derived from, each genomic region in a regions dataset will have either 
a single xyz location associated with it or a cluster of xyz locations associated with it. Depending on the type of 
experiment a .swb file is derived from, each genomic region in a regions dataset will have either a single XYZ location 
associated with it for each trace, or a cluster of XYZ locations for each trace. The PointType attribute in the header 
group specifies "SINGLE_POINT" or "MULTI_POINT" accordingly.

#### Single Point
For a **SINGLE_POINT** file, the **spatial_position** group contains one XYZ dataset per trace. 
The datasets are named **t** followed by an underscore (**_**) followed by an integer number that indicates the trace 
number. The first trace dataset is named **t_0** and subsequent traces are **t_1**, **t_2**, etc. Each dataset associates 
a one-to-one correspondence between a genomic region and a XYZ location. 

Figure 2 illustrations the association between row 1 of the regions table and row 1 of each single-point xyz dataset:

![Genomic Extent - XYZ Association - Single Point ](img/region-xyz-single-point.jpg)

<p style="text-align: center;">
Figure 2
</p>

Figure 3 shows an example file format diagram on the left and a screenshot of a Spacewalk ball-and-stick rendering of a 
**single_point** file on the right.

_Click the file format diagram for a larger view. Click the Spacewalk rendering screenshot for a live, interactive session 
with the app._

<table>
  <tr>
    <td><a href="img/hdf5-structure-ball-stick.png" target="_blank"><img src="img/hdf5-structure-ball-stick-thumbnail.jpg" alt="Single Centroid Spatial Data Type" style="width:auto;"/></a></td>
    <td><a href="https://tinyurl.com/26nef3oj" target="_blank"><img src="img/ball-stick-rendering-thumbnail.jpg" alt="Ball & Stick Rendering" style="width:auto;"/></a></td>
  </tr>
</table>

<p style="text-align: center;">
Figure 3
</p>

#### Multi-Point

For a  **MULTI_POINT** file, the **spatial_position** group contains multiple XYZ datasets per trace. The traces are 
represented as groups named **t** followed by an underscore (**_**) followed by an integer number that indicates the 
trace number. The first trace group is named **t_0** and subsequent traces are **t_1**, **t_2**, etc. Each trace group 
contains a collection of datasets. Each dataset contains a cluster of XYZ locations associated with a single genomic 
region in the **regions** dataset. The dataset name associates the cluster with the corresponding genomic region. 
The dataset **r_0** contains the cluster of points for the region in the 0th row of the regions dataset, **r_1** contains 
the cluster of points for the region in the 1st row, etc.  

Figure 4 illustrations the association between row 3 of the regions table and the xyz dataset named **r_3** containing 
a cluster of associated xyz locations The xyz dataset of one of a collection of xyz datasets with the trace group **t_1**:

![Genomic Extent - XYZ Association - Multi Point ](img/region-xyz-multi-point.jpg)

<p style="text-align: center;">
Figure 4
</p>

Figure 5 shows an example file format diagram on the left and a screenshot of a Spacewalk point-cloud rendering of a 
multi point file on the right. Each cluster of color xyz points corresponds to a different genomic region.

_Click the file format diagram for a larger view. Click the Spacewalk rendering screenshot for a live, interactive session with the app._

<table>
  <tr>
    <td><a href="img/hdf5-structure-pointcloud.png" target="_blank"><img src="img/hdf5-structure-pointcloud-thumbnail.jpg" alt="Single Centroid Spatial Data Type" style="width:auto;"/></a></td>
    <td><a href="https://tinyurl.com/29nce5ds" target="_blank"><img src="img/pointcloud-rendering-thumbnail.jpg" alt="Ball & Stick Rendering" style="width:auto;"/></a></td>
  </tr>
</table>

<p style="text-align: center;">
Figure 5
</p>
