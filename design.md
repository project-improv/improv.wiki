## Master Server
 - Purpose: To handle the entire pipeline and communication between other classes in the system. Also manages disk I/O for now.
 - Not persistent. Created during system initialization based on user input or config files.
 - Class name: NeuralNexus

### Attributes
 - All other objects in the processing pipeline
### Methods
### Test cases
 - Unit and system integration tests


## Front Panel
 - Purpose: To handle all visualization and user input. Communicates with the server. 

### Attributes
 - ConfigParam
### Methods
### Test cases


## Configuration Parameters
 - Purpose: To contain any and all configuration parameters for the experiment.
 - Logs (via the server) initial and changed states
 - Class also wraps CNMFParams

### Attributes
### Methods
### Test cases


## Image Acquisition
 - Purpose: Acquire an image from a source to hand off to the server.
 - Implements some kind of buffer to ensure no lost frames.
 - Class wraps imagemp functionality

### Attributes
### Methods
### Test cases


## [Image Processing](process)
 - Purpose: Given an image (from file or shared structure), produce neural activity information.
 - Should include motion stabilization, neuron-finding, and spike identification.
 - Class wraps CaImAn functionality (OnACID, CNMF)

### Attributes
### Methods
### Test cases


## Activity
 - Purpose: To contain the object describing neural activity
 - Potentially a subclass (attribute) of the server
 - Class name: NeuralExciton
 - Class wraps CaImAn objects (Estimates)

### Attributes
### Methods
### Test cases


## Inference
 - Purpose: Given some neural activity, produce an online estimate of the effects of each neuron's response. 
 - Class name: Neurlock

### Attributes
### Methods
### Test cases


## Stimulation
 - Purpose: To send a stimulus to the subject under study.
 - Class: not yet implemented