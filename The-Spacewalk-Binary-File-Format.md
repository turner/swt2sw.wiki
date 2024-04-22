### 1. Overview
The Spacewalk binary file format (.swb) is an extensible format for the visualization of 3D genomic data with the [Spacewalk visualization tool](https://spacewalk-site.netlify.app/).
Typical datasets include super-resolution chromatin tracing data and genomic simulation data. 

### 2. File Structure and Organization
The Spacewalk binary file format is based on HDF5 (The Hierarchical Data Format). HDF5 is a hierarchical format. Key HDF5 concepts are:
- **Groups**: The HDF5 analog to a directory of a computer file system (or folder of a graphical user interface).
- **Datasets**: The M by N array that stores a particular chunk data in the file. Dimensions of the array are chosen based on the type of data stored.
- **Attributes**: A property of groups and datasets that enables optional storage of associated metadata as key/value pairs.

What follows is a detailed description of the organization of the file format. The .swb format supports genomic spatial data types

<div style="display: flex; justify-content: space-around; align-items: center;">
    <figure>
        <a href="img/hdf5-structure-ball-stick.png" target="_blank">
            <img src="img/hdf5-structure-ball-stick-thumbnail.jpg" alt="First Image Description" style="width:512px;">
        </a>
        <figcaption style="text-align: center;">Figure 1: First Image Caption</figcaption>
    </figure>
    <figure>
        <a href="img/hdf5-structure-pointcloud.png" target="_blank">
            <img src="img/hdf5-structure-pointcloud-thumbnail.jpg" alt="Second Image Description" style="width:512px;">
        </a>
        <figcaption style="text-align: center;">Figure 2: Second Image Caption</figcaption>
    </figure>
</div>


[![Hierarchical Structure of Spacewalk File](img/hdf5-structure-ball-stick-thumbnail.jpg)](img/hdf5-structure-ball-stick.png)

### Single Centroid Spatial Data
<figure>
    <img src="img/hdf5-structure-ball-stick.png" style="width:100%; max-width:1024px;"/>
    <figcaption>Figure 1: Hierarchical Structure of a single centroid Spacewalk .swb file</figcaption>
</figure>

### Multi-Point Spatial Data
<figure>
    <img src="img/hdf5-structure-pointcloud.png" style="width:100%; max-width:1024px;"/>
    <figcaption>Figure 2: Hierarchical Structure of a multi-point Spacewalk .swb file</figcaption>
</figure>
