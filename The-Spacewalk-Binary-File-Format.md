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
figure 1

The header group ![Header Group](img/header.png "Header Group") does not contain anything. It's attribute property is used
to store required metadata:
- Author
- Date of creation
- Format: This will always be the three letters swb
- Genome: A valid genome ide
- Point_type: This will be described later in this document

A file contains one or more ensemble groups, shown in figure 1 by the ![All Groups](img/ensemble-groups.jpg). The naming
conventions for ensemble groups is: string followed by an underscore (_) followed by a digit. Digits must be in consecutive order. 
An ensemble group's attribute property is used to store a name associated with the ensemble (e.g., IMR90).

An ensemble group contains two groups:
- genomic position ![Genomic Position](img/genomic-position.jpg)
- spatial position ![Spatial Position](img/spatial-position.jpg)

#### Single Centroid Spatial Data

*(click image to enlarge)*

[![Single Centroid Spatial Data Type](img/hdf5-structure-ball-stick-thumbnail.jpg)](img/hdf5-structure-ball-stick.png)
figure 2

#### Multi-Point Spatial Data

*(click image to enlarge)*

[![Multi-Point Spatial Data Type](img/hdf5-structure-pointcloud-thumbnail.jpg)](img/hdf5-structure-pointcloud.png)
figure 3
