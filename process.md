## Pipeline for online processing using CaImAn

### Initialization
 - Get CNMFParams or similar object from server
 - Instantiate OnACID object using CNMFParams 
 - Call OnACID.initialize_online()

### Real-time processing
Overall need to break up and wrap existing OnACID.fit_online()
 - Wait for frame from server
 - For each given frame, run local method process_frame()
   * Adjust frame based on downsampling, normalizing
   * Motion correction
   * If requested, also update shapes for neuron finding
 - Return Estimates or similar object to data store