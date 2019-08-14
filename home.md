Welcome to the rasp wiki!

## Table of Contents

 - [Project Overview](overview)
 - [System Design](design)
 - [API](interfaces)
 - [Milestones](milestones)
 - [System Operation](operation)

## Module Documentations
 - [Acquirer](Data Acquisition)

## File system structure

Plan for organizing the repo:

 - `data/`: Symbolic links to synced folders (such as Dropbox) with large data files
 - `doc/`: Text-based documentation not already added into Python docstrings 
 - `src/`: Top-level directory for all source code. Further divided into modules, e.g. `src/visual/`
 - `test/`: Top-level directory for all test code. Mirrors the src directory structure