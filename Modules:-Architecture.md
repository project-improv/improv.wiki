## Tweak
Reads in from yaml configuration file (self.configFile) two pieces of information: Modules and Connections.
```
Tweak():
  self.configFile
  self.modules = {}
  self.connections = {}
```

### Modules
For each module description, create a TweakModule object. Tweak then puts the TweakModule object into a dictionary self.modules with key TweakModule.name: `self.modules.update({name:TweakModule})` 

#### TweakModule
```
TweakModule():
  self.name
  self.packagename
  self.classname
  self.options
```

Has a name (typical an overall type of module, e.g., Visual or Processor) which must be unique;
a packagename and classname used for instatiation;
and any other optional arguments passed onto the class instance. 

### Connections
Simply reads in the list of connections and puts them into a dictionary self.connections: `self.connections.update({name:connection})`. 
Connection is a list itself of drains, and name is the desired source of the connection (some class.q_out, typically). 

----------------------------------
## Nexus
The Nexus controller also has information about modules and connections, loaded from Tweak. 

### Modules
First, Nexus gets `self.tweak.modules` from Tweak and instantiates each item based on the TweakModule.classname, etc. It ensures each modules gets a store connection and signal and communication Links (`q_comm, q_sig`).
It then only stores the name and instance in the dictionary self.modules: `self.modules.update({name:instance})`.
It also stores the signal and communication Links in two other dictionaries `self.comm_queues` and `self.sig_queues`.

This is not to be confused with the modules dictionary in Tweak, though they use the same `name` as a key. Tweak stores configuration information (options, user input) and Nexus stores runtime information. A Tweak object can be saved for later usage; Nexus cannot.  

### Connections
For each source and drain (list) in `self.tweak.connections` is used to create new Links and assign them to the relevant modules. 
(If there are multiple drains, a MultiLink is used to replicate information from the single source to each drain.)
The module `name` (again, consistent between Tweak.modules and Nexus.modules) is used as a part of each Link name. Link.name is typically `name+'_multi'` or `name+'_'+drain_name` to uniquely identify that Link and give a clue as to its purpose. 

#### Link
```
Link(): or MultiLink():
  self.name
  self.start
  self.end
```
For identification, each Link has a name, source (start), and drain (end). In the case of a MultiLink, `self.end` is a list.

 