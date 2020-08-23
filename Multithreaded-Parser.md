## Diagram of Multithreaded Parser Threads and Learner Thread
Below is a diagram of the new code structure for the parser and learner components of the VW code. 

Previously, VW used one parse thread and one learner thread. Much of the process for the parse threads was the same as is represented in the “Parse Threads” component of the diagram below. However,  now, instead of creating one parse thread in _start_parser_, the code now creates a vector of parse threads. Each parse thread runs the main parse loop, which will take in one line of input from the input queue and parse it to one example to be used in learning in the ML engine. And, instead of getting a line of input from the input file, converting it to an example, and pushing this to the examples queue, the parse threads now get a line of input from the input queue, atomically reserve a slot in the example queue, and then parse this line of input into an example.

![Diagram of Multithreaded Parser Threads and Learner Thread](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/Multithreaded%20Parse%20_%20Learner%20Thread%20Diagram%203.0.png)

## Number of Parse Threads
The number of parse threads in this vector is specified by the command line option ```--num_parse_threads```, and defaults to 1. The number of parse threads to specify is up to the user. The user can refer to the [Performance](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Performance) wiki page to learn more about sample timings taken for different numbers of parse threads and use these metrics to inform their decision about the number of parse threads to use. To learn more about how to use the ```--num_parse_threads``` command line option, refer to the [User Documentation](https://github.com/cassmarcussen/vowpal_wabbit/wiki/User-Documentation) wiki page.

## Details on the Steps of Each Process
The following content of this wiki page will elaborate on each step of the process described above.

### Flow of steps on each Parse thread

### Flow of steps on the Learner thread

### Examples Queue Implementation

## Animation of How Datafile Ordering is Maintained
Below is a visual of how the ordering of the datafile is preserved. 

![Animation of How Datafile Ordering is Maintained](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/DatafileOrdering.gif)