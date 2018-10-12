## Overview of real-time analysis platform

### User pipeline
 - Configure experimental setup: 
   * Choose image acquisition source, which chooses an Acquisition module
   * Choose processing sources, currently only caiman. Can be broken out: 
       + Motion correction
       + Neuron/component identification
       + Spike extraction
   * Choose analysis sources to obtain inferences
   * Configure other experimental parameters (size, rate, expected components, etc)
   * Configure display options: either choose module, or configure default visualization

 - Initialize server:
   * Load data store -- need to consider persistence between days and sessions
   * Load chosen experimental parameters
   * Initialize chosen pipeline components

 - Run server:
   * Pipeline components wait or run depending on signals from nexus server
   * Front end interfaces with the user and the server

