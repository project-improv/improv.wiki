Raw image frames can be sent into the system using a HDF5 file and MATLAB.

## From Scanbox
Scanbox offers real-time frame sharing via a memory-mapped file [Scanbox link](https://scanbox.org/2016/02/11/memory-mapped-data-sharing-for-real-time-processing/). However, these could only be accessed quickly within the MATLAB infrastructure. Therefore, we need to create another MATLAB instance in order to access the memory-mapped data.

Here, we start a MATLAB instance using the MATLAB Engine API for Python 
```matlab
print s
```

```python
s = "Python syntax highlighting"
print s
```