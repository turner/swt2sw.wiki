### 1. Overview
The Spacewalk binary file format (.swb) is an extensible format for the visualization of 3D genomic data with the [Spacewalk visualization tool](https://spacewalk-site.netlify.app/).
Typical datasets include super-resolution chromatin tracing data and genomic simulation data. 

### 2. File Structure
The Spacewalk binary file format is based on HDF5 (The Hierarchical Data Format). HDF5 is a hierarchical format. Key HDF5 concepts are:
- **Root**: Entry point containing all top-level groups.
- **Groups**: The HDF5 analog to a directory of a computer file system (or folder of a graphical user interface).
- **Datasets**: The M by N array that stores a particular chunk data in the file. Dimensions of the array are chosen based on the type of data stored.
- **Attributes**: A property of groups and datasets that enables optional storage of associated metadata as key/value pairs.

### 3. Data Description
<table>
<tr>
  <td>
    <img src="path_to_your_image.png" alt="Hierarchical Structure" width="300"/>
  </td>
  <td>
    <strong>Groups and Datasets Description:</strong><br>
    <ul>
      <li><strong>Root:</strong> Entry point containing all top-level groups.</li>
      <li><strong>Group1:</strong> Stores specific datasets related to X data.</li>
      <li><strong>Dataset A:</strong> Contains information about Y.</li>
      <li><strong>Attributes:</strong> Metadata describing Z.</li>
    </ul>
  </td>
</tr>
</table>