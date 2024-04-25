### 1. Overview
The Spacewalk binary file format (.swb) is an extensible format for the visualization of 3D genomic data with the [Spacewalk visualization tool](https://spacewalk-site.netlify.app/).
Typical datasets include super-resolution chromatin tracing data and genomic simulation data. 

### 2. File Structure and Organization
The Spacewalk binary file format is based on HDF5 (The Hierarchical Data Format). HDF5 is a hierarchical format. Key HDF5 concepts are:
- **Groups**: The HDF5 analog to a directory of a computer file system (or folder of a graphical user interface).
- **Datasets**: The M by N array that stores a particular chunk data in the file. Dimensions of the array are chosen based on the type of data stored.
- **Attributes**: A property of groups and datasets that enables optional storage of associated metadata as key/value pairs.

What follows is a detailed description of the file format. Figure 1 shows the main groups that make up the file format.

![All Groups](img/groups.jpg)  
<p style="text-align: center;">
figure 1
</p>



The header group ![Header Group](img/header.png "Header Group") does not contain anything. It's attribute property is used
to store required metadata:
- Author
- Date of creation
- Format: This will always be the three letters **swb**
- Genome: A valid **genome** id
- Point_type: Either **single_point** or **multi_point**. Described later in this document

A file contains one or more ensemble groups: ![Ensemble Groups](img/ensemble-groups.jpg). An ensemble group is a collection
of ensembles. A single ensemble is a collection of traces that are rendered and interacted with in Spacewalk. The naming
conventions for ensemble groups is a string followed by an underscore ( _ ) followed by a digit. Digits must be in sequential
order. An ensemble group's attribute property is used to store a name associated with the ensemble (e.g., IMR90).

The ensemble group is parent to two child groups:  

#### Genomic Position  
The genomic position group ![Genomic Position](img/genomic-position.jpg) contains a dataset named 'regions'. 
The 'regions' dataset is a two-dimensional array of **genomic extent**s. Each **genomic extent** is a list of three items:
**chromosome-name, extent-start, extent-end**. Here is an example 'regions' dataset:

![Regions Dataset](img/regions.jpg)

Depending on the type of experiment a .swb file is derived from, each genomic extent in a regions dataset will have either 
a single xyz location associated with it or a cluster of xyz locations associated with it. The next section will describe
these two xyz data types.

#### Spatial Position 
The spatial position group ![Spatial Position](img/spatial-position.jpg) contains xyz datasets associated with the 
genomic extents in the 'regions' dataset. There are two types of xyz datasets: single-point and multi-point, described below.

#### Single Point

A single-point xyz data set associates a one-to-one correspondence between a genomic extent and a xyz location. 
Figure 3 shows a file format diagram on the left. A collection of single-point xyz datasets are contained within the spatial-position 
group. For a given dataset, each row of xyz values corresponds to a row of the same index in the **regions** dataset. 

Figure 2 illustrations the association between row 1 of the regions table and row 1 of each single-point xyz dataset:

![Genomic Extent - XYZ Association - Single Point ](img/region-xyz-single-point.jpg)

<p style="text-align: center;">
figure 2
</p>

The naming convention for these xyz dataset is the letter **t** followed by an underscore ( _ ) followed by a digit.
Digits must be in sequential order. The Header group attribute **point_type** is set to **single_point**. In Figure 3 at 
the right is a screenshot of a single-point xyz dataset rendered in Spacewalk as a ball & stick model.

_Click the file format diagram for a larger view. Click the Spacewalk rendering screenshot for a live, interactive sesion with the app._

<table>
  <tr>
    <td><a href="img/hdf5-structure-ball-stick.png" target="_blank"><img src="img/hdf5-structure-ball-stick-thumbnail.jpg" alt="Single Centroid Spatial Data Type" style="width:auto;"/></a></td>
    <td><a href="https://tinyurl.com/26nef3oj" target="_blank"><img src="img/ball-stick-rendering-thumbnail.jpg" alt="Ball & Stick Rendering" style="width:auto;"/></a></td>
  </tr>
</table>

<p style="text-align: center;">
figure 3
</p>


#### Multi-Point

A multi-point data set associates a single genomic extent with a cluster of xyz locations rather than a single xyz location.
In figure 5 below, the file format diagram at left shows a spatial-position group there is a collection of trace groups.
Each trace group contains a collection of xyz datasets. Each xyz dataset is a cluster of xyz locations associated with a single 
genomic extent. 

Figure 4 illustrations the association between row 3 of the regions table and the xyz dataset named **r_3** containing 
a cluster of associated xyz locations The xyz dataset of one of a collection of xyz datasets with the trace group **t_1**:

![Genomic Extent - XYZ Association - Multi Point ](img/region-xyz-multi-point.jpg)

<p style="text-align: center;">
figure 4
</p>

The naming convention for trace groups and the xyz datasets contained within each trace group is as follows:

- trace group: the letter **t** followed by an underscore ( _ ) followed by a digit. Trace group numbering is sequential

- xyz dataset: the letter **r** followed by an underscore ( _ ) followed by a digit. The digit used corresponds to a
row of the regions dataset. For example, in figure 3 trace group **t_1** contains xyz dataset **r_0** associated
with the genomic extent at **row 0** of the regions dataset. It also contains xyz dataset **r_3** associated
with the genomic extent at **row 3** of the regions dataset.

The Header attribute **point_type** is set to **multi_point**

Figure 5 at right shows a screenshot of a multi-point dataset rendered in Spacewalk as a pointcloud. Each xyz cluster is 
colored according to the genomic extent it is associated with.

_Click the file format diagram for a larger view. Click the Spacewalk rendering screenshot for a live, interactive sesion with the app._

<table>
  <tr>
    <td><a href="img/hdf5-structure-pointcloud.png" target="_blank"><img src="img/hdf5-structure-pointcloud-thumbnail.jpg" alt="Single Centroid Spatial Data Type" style="width:auto;"/></a></td>
    <td><a href="https://tinyurl.com/29nce5ds" target="_blank"><img src="img/pointcloud-rendering-thumbnail.jpg" alt="Ball & Stick Rendering" style="width:auto;"/></a></td>
  </tr>
</table>

<p style="text-align: center;">
figure 5
</p>
