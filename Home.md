## Overview
This wiki page describes the new features built during work on [Project #3: Parallelized Parsing](https://vowpalwabbit.org/rlos_projects.html#3-parallelized-parsing) for the RL Open Source Fest during Summer 2020. Here is the project overview: 

Modern machines often utilize many threads to achieve performance. VW currently uses a single parse thread and a single learner thread, and parsing is often the bottleneck. Extending the parser to support many threads will allow us to better utilize resources.

### Goals
- Produce wiki page outlining design and usage (i.e. the Wiki page you are reading currently)
- Extract parser to standalone component
- Spawn threads for parse jobs
- Ensure original ordering in datafile is preserved
### Stretch Goals
- Lock free synchronization of threads
- Use all reduce to support multi threaded learning
- Separate I/O threads from parse threads

## Navigating the Parallelized Parsing Wiki
To learn more about the technical details and design decisions of this project, refer to the [Technical Documentation](Technical-Documentation) wiki page.

To learn more about each feature implemented, refer to the following wiki pages: 
- [An In-Depth Look at Design Changes](An-In-Depth-Look-at-Design-Changes)
  * [Separate I/O Thread from Parse Threads](Separate-IO-Thread-from-Parse-Threads)
  * [Multithreaded Parser](Multithreaded-Parser)

To learn more about performance for different numbers of parse threads, refer to the [Performance](Performance) wiki page

To learn more about how to use these features, refer to the [User Documentation](User-Documentation) wiki page.
