## OnACID

### Attributes
 - params: CNMFParams
 - estimates: Estimates
 - N: int from columns in estimates.A, # of imaged sources
 - M: int from params and self.N, # of total components (background + imaged)
 - dims: (int,int) dimensions of FOV in pixels
 - ind_A: index matrix of Ab stacked matrix; separate from estimates

 - update_counter: array counter for updating shapes, for each component
 - time_neuron_added: array of 'when' component are added
 - time_spend: cumulative time spent running

 - loaded_model: keras model from json; optional

Below from update_num_components: Potentially problematic.
 - rhos_buf: RingBuffer, after update, from estimates.rho_buf. Unused.
 - ind_new_all: Unused.
 - cnn_pos:  Unused.

### Methods
 - fit_next: fits the next frame, updates the object
 - _prepare_object: prepares the online object given some estimates
 - init_shapes_and_sufficient_stats: estimate shapes on initial batch
 - update_num_components: check for new components in residual buffer, adds if needed
 - get_candidate_components: extract new candidate components and test them
