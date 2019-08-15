Raw image frames can be sent into the system using a HDF5 file and MATLAB.

## From HDF5
Using the demo file from CaImAn, `Tolias_mesoscope_1.h5`, the system gets the image stack in NumPy array and sends out images every `1/framerate` second.

## From Scanbox
Scanbox offers real-time frame sharing via a memory-mapped file ([more details](https://scanbox.org/2016/02/11/memory-mapped-data-sharing-for-real-time-processing/)). However, these could only be accessed quickly within the MATLAB infrastructure. Therefore, we need to create another MATLAB instance in order to access the memory-mapped data.

To demonstrate data transfer from a memory-mapped file, we create a test system with two files: `header` and `img` (check the comments in `generator.m`). The header is an int16 array that contains status information (clear to start, new data available). The img is an struct int16 array with dimensions of a single image frame. Make sure to run `generator.m` before running `improv`.

In `acquirer_matlab.py`, we start a MATLAB instance using the MATLAB Engine API for Python and create a `memmapfile` object. MATLAB commands can be executed using the `eng.eval` function. **Important: note that running any MATLAB commands that do not have a return value requires the keyword** `nargout=0`.

```python
eng = matlab.engine.start_matlab()
eng.eval('a = 2', nargout=0)
```

When the module receives the `run` signal, it changes a value in the `header` array to start data generation by `generator.m`. To receive data, the system runs a MATLAB snippet that holds the execution until the image is updated by `generator.m`. Afterwards, the new image is retrieved and converted into a NumPy array.

```python
raw: matlab.mlarray.int16 = self.eng.eval('img.Data.data')
frame = np.array(raw._data).reshape(raw.size[::-1]).T
```
### Benchmark
<p align="center"><img width="600" alt="Time per cycle of MATLAB acquisition" src="https://user-images.githubusercontent.com/34997334/63043443-40a05080-be9a-11e9-9a68-82331616b30e.png"></p>

## From ScanImage
ScanImage offers the ability user-defined functions upon a [pre-defined event](http://scanimage.vidriotechnologies.com/display/SI2019/User+Functions). An example code to grab frames is available at the bottom of [this page](http://scanimage.vidriotechnologies.com/display/SI2019/ScanImage+API). Like in the case of Scanbox, we can write this data down into a memory-mapped file, which is being monitored by `improv`.