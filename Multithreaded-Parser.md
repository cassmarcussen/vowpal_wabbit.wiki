## Diagram of Multithreaded Parser Threads and Learner Thread
Below is a diagram of the new code structure for the parser and learner components of the VW code. 

Previously, VW used one parse thread and one learner thread. Much of the process for the parse threads was the same as is represented in the “Parse Threads” component of the diagram below. However,  now, instead of creating one parse thread in _start_parser_, the code now creates a vector of parse threads. Each parse thread runs the main parse loop, which will take in one line of input from the input queue and parse it to one example to be used in learning in the ML engine. And, instead of getting a line of input from the input file, converting it to an example, and pushing this to the examples queue, the parse threads now get a line of input from the input queue, atomically reserve a slot in the example queue, and then parse this line of input into an example.

![Diagram of Multithreaded Parser Threads and Learner Thread](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/Multithreaded%20Parse%20_%20Learner%20Thread%20Diagram%203.0.png)

## Number of Parse Threads
The number of parse threads in this vector is specified by the command line option ```--num_parse_threads```, and defaults to 1. The number of parse threads to specify is up to the user. The user can refer to the [Performance](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Performance) wiki page to learn more about sample timings taken for different numbers of parse threads and use these metrics to inform their decision about the number of parse threads to use. To learn more about how to use the ```--num_parse_threads``` command line option, refer to the [User Documentation](https://github.com/cassmarcussen/vowpal_wabbit/wiki/User-Documentation) wiki page.

## Details on the Steps of Each Process
The following content of this wiki page will elaborate on each step of the process described above.

### Flow of steps on each Parse thread
The number of parse threads to use is specified on the command line with the option ```--num_parse_threads```. We create a vector with a number of parse threads corresponding to the number specified.

On each parse thread, while we have input on the “input queue” that is unparse, we get a line of input to the input queue and atomically push an empty, unparsed example to the examples queue. We atomically push an empty, unparsed example to the examples queue as part of the process of maintaining datafile ordering in the order of the examples used by the ML engine. More information about the process in which we maintain datafile ordering is explained in the section below, [Animation of How Datafile Ordering is Maintained](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Multithreaded-Parser).

Once we pop a line of input from the input queue and reserve a slot for the example corresponding to this line of input on the examples queue, we work on parsing this line of input into an example. We use functions found in ```parse_example.h```, ```parse_example.cc``` and ```parse_dispatch_loop.h``` to accomplish this process for text input.

Once the line of input on the parse thread is parsed into an example, we notify the learner thread that the particular example is parsed. The learner will need to wait until this example is parsed in order to pop it from the “examples queue” and use it to learn. We accomplish this using condition variables.

### Flow of steps on the Learner thread
At some point in the flow of the learner thread, a function is called to process examples. In this function, an example is popped from the examples queue. More precisely, a pointer is returned to an example. Once the example this pointer is pointing to is parsed, we can use this example on the learner thread to learn. We must wait until we are notified by the parse thread that the example we are waiting for (i.e. the example popped, which is the first example in the examples queue) is done being parsed. Once the example is done being parsed, we return this example.

The modified part of the learner thread for this project is primarily the ```get_example``` function in ```parser.cc``` that the learner thread calls. We modified this function to use condition variables to wait until the popped example is parsed before returning the example and proceeding.

### Examples Queue Implementation

## Animation of How Datafile Ordering is Maintained
Below is a visual of how the ordering of the datafile is preserved. 

![Animation of How Datafile Ordering is Maintained](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/DatafileOrdering.gif)