### 1. Overview
The Spacewalk binary file format (.swb) is an extensible format for the visualization of 3D genomic data with the [Spacewalk visualization tool](https://spacewalk-site.netlify.app/).
Typical datasets include super-resolution chromatin tracing data and genomic simulation data. 

### 2. File Structure and Organization
The Spacewalk binary file format is based on HDF5 (The Hierarchical Data Format). HDF5 is a hierarchical format. Key HDF5 concepts are:
- **Groups**: The HDF5 analog to a directory of a computer file system (or folder of a graphical user interface).
- **Datasets**: The M by N array that stores a particular chunk data in the file. Dimensions of the array are chosen based on the type of data stored.
- **Attributes**: A property of groups and datasets that enables optional storage of associated metadata as key/value pairs.

What follows is a detailed description of the file format. The .swb format supports two spatial data types:

#### Single Centroid Spatial Data

*(click image to enlarge)*

[![Single Centroid Spatial Data Type](img/hdf5-structure-ball-stick-thumbnail.jpg)](img/hdf5-structure-ball-stick.png)

#### Multi-Point Spatial Data

*(click image to enlarge)*

[![Multi-Point Spatial Data Type](img/hdf5-structure-pointcloud-thumbnail.jpg)](img/hdf5-structure-pointcloud.png)
