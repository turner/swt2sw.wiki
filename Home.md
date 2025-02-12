# swt2sw

A tool to convert legacy Spacewalk text-based files (`.swt`) to Spacewalk binary files (`.sw`). Spacewalk binary files are based on the Hierarchical Data Format (HDF5).

## Installation

**Tested with Python 3.12.2**

```
pip install git+https://github.com/turner/swt2sw.git
```

## Command Line Usage

Convert a ball & stick file in legacy text-based (`.swt`) format to a binary (`.sw`) format. The use of `-single-point` indicates the data has a single xyz location for a single genomic extent

```commandline
swt2sw -f ball-and-stick.swt -n ball-and-stick -single-point
```

Convert a pointcloud file in legacy text-based (`.swt`) format to a binary (`.sw`) format. The use of `-multi-point` indicates the data has multiple xyz location for a single genomic extent

```commandline
swt2sw -f pointcloud.sw -n pointcloud -multi-point
```

## Example

```commandline
wget "https://www.dropbox.com/scl/fi/6e0mgljxd9pqo7coi5dy7/ball-and-stick.sw?rlkey=flan64vir2791z78knpotbpcb&dl=0" -O ball-and-stick.sw
pip install git+https://github.com/turner/sw2swb.git
swt2sw -f ball-and-stick.swt -n ball-and-stick -single-point
```
