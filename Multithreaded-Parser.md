## Diagram of Multithreaded Parser Threads and Learner Thread
Below is a diagram of the new code structure for the parser and learner components of the VW code. Essentially, instead of creating one parse thread in _start_parser_, the code now creates a vector of parse threads. Each parse thread runs the main parse loop. The number of parse threads in this vector is specified by the command line option _--num_parse_threads_, and defaults to 1.

![Diagram of Multithreaded Parser Threads and Learner Thread](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/Multithreaded%20Parse%20_%20Learner%20Thread%20Diagram%202.0.png)

## Animation of How Datafile Ordering is Maintained
Below is a visual of how the ordering of the datafile is preserved. 

![Animation of How Datafile Ordering is Maintained](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/DatafileOrdering.gif)