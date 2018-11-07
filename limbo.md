## Limbo data store client

### Data store locations
Each Limbo client maintains a dict of the names of objects it has stored and their plasma ObjectIDs:

`   self.stored contains {object_name:object_id} `

This dict can be obtained by Nexus for coordination among Limbo clients, limbo1.getStored(), and then passed to new clients, limbo2.addStored().

To aid information passing/tracking, each Limbo client also needs to identify the source of this storage:

`   self.stored = {'myself': {name1:id1, name2:id2}, 
                  'acquisition1': {name3:id3, name2:id4}} `

so name domains can overlap between modules. ObjectIDs must continue to be unique. 
