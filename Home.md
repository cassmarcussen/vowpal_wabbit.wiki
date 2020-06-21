For the RL Open Source Fest, I worked on Project #3, Parallelized parsing. 

Below is the project description: 
## Overview
Modern machines often utilize many threads to achieve performance. VW currently uses a single parse thread and a single learner thread, and parsing is often the bottleneck. Extending the parser to support many threads will allow us to better utilize resources.

## Goals
- Produce wiki page outlining design and usage
- Extract parser to standalone component
- Spawn threads for parse jobs
- Ensure original ordering in datafile is preserved
## Stretch Goals
- Lock free synchronization of threads
- Use all reduce to support multi threaded learning
- Separate I/O threads from parse threads