Raw image frames can be sent into the system using a HDF5 file and MATLAB.

## Scanbox to Python
Scanbox offers real-time frame sharing via a memory-mapped file `https://scanbox.org/2016/02/11/memory-mapped-data-sharing-for-real-time-processing/`. However, these could only be accessed quickly within the MATLAB infrastructure. Therefore, we need to create another MATLAB instance in order to access the memory-mapped data.

A memory-mapped file is represented by a memmapfile object. Data could be accessed using the .Data notation.
```matlab
print s
```


```python
s = "Python syntax highlighting"
print s
```