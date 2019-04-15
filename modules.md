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

Has a name (typical an overall type of module, e.g., Visual or Processor);
a packagename and classname used for instatiation;
and any other optional arguments passed onto the class instance. 

### Connections
Simply reads in the list of connections and puts them into a dictionary self.connections: `self.connections.update({name:connection})`. 
Connection is a list itself of drains, and name is the desired source of the connection (some class.q_out, typically). 