## Diagram of the I/O Thread and a Single Parse Thread

Below is a diagram of the separation of the IO thread from the Parse thread. 

Previously, instead of popping from a queue containing input lines, the parse thread would access the _readto_ method in io_buf.h directly. Separating the retrieval of the input from the parsing of the input allows for the two processes to occur in parallel. As described in the [“An In-Depth Look at Design Changes”](https://github.com/cassmarcussen/vowpal_wabbit/wiki/An-In-Depth-Look-at-Design-Changes#separate-io-thread) wiki page, the benefits of separating the IO thread from the Parse threads is elaborated on. These include necessity in order to multithread the parser, as well as benefits for having a modular design and improving performance.

![Diagram of IO and Parse Thread](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/I_O%20and%20Parse%20Thread%20Diagram%202.0.png)

## Details on the Steps of Each Process

The following content of this wiki page will elaborate on each step of the process described above. 

### Flow of steps on the IO thread
The IO thread essentially reads from the input file and adds the lines of input to the input queue, for the parser to pop from and parse to examples, for each line of input.

In the diagram above, the while loop on the IO thread (“While we have input left to iterate through”) is controlled by the output and signalling of the reader function for each type of input. Two input types, text and cache, are supported by the modifications made in the Parallelized Parsing project. These input types must be handled differently in the VW code. This is because of the format of each of these input types and what information these formats tell us. Text input is of ascii form, as is JSON input. For text input, one line of input corresponds to exactly one example to parse. We know this information before parsing the line of input into an example. Therefore, we can properly add each line of input to the input queue one-by-one. However, the cache input is of binary form. We cannot know how much of the binary input needs to be parsed into one example until we actually do this parsing into one example. Therefore, we must add all of the binary input originally into the input queue, and then parse examples from this input and push back onto the input queue, until there is no more of the binary input file left to read and parse.

Therefore, we have implemented the I/O thread’s reading from the input file with different function pointers referenced for ascii input and binary input. The while loop continues in the I/O thread for ascii input until we have 0 bytes left to read, and the while loop halts after originally adding all of the input to the input queue for the binary input format (since we need to parse into an example to know how much to add to the queue and this parsing must be handled in a separate parse thread).

The steps of “read[ing] a line of input” and “add[ing] the line of input to the input queue” are controlled by the ```read_input_file_ascii``` function for the ascii input format and is controlled by the ```read_input_file_binary``` function for the binary input format. ```read_input_file_ascii``` calls the ```readto``` function already implemented in VW, and ```read_input_file_binary``` calls a function ```read_all_data``` that we created to read all the data from an input file.

### Flow of steps on the Parse thread
We provide below a description of the processes in the parse thread that relate to interactions with the I/O Thread. More information about how the parse threads work, what functions they call, and how we made the parser multithreaded can be found on the [Multithreaded Parser](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Multithreaded-Parser) wiki page.

The flow of the parse thread is as follows: While we are not done parsing through all of the input, we wait until the input queue is non-empty, we pop a line of input from the input queue, and we parse this line of input into an example.

The while loop, i.e. “while we are not done parsing through all of the input” is controlled by how the “pop” function of the VW ```ptr_queue``` is implemented. The input queue is a ```ptr_queue```, and the ```ptr_queue``` “pop” function returns a nullptr when the input queue has size zero and a “done” flag has been set for the queue. We continue the while loop until both of these stopping conditions are true for the input queue.

For the step of “wait[int] until the input queue is non-empty”, we also utilize the functionality of the ```ptr_queue```’s “pop” method, which will use a condition variable to wait until the input queue has input before proceeding.

The line of input will be parse on a parse thread after it is popped from the input queue. The process of parsing input into an example is handled by the ```read_features_string``` function for text input, and is handled by the ```read_cached_features``` function for cache input.

In the process of designing the use of the input queue and how it is implemented, there were many iterations in the design, motivated first by a need to learn fundamental concepts in multithreaded and later by a need to improve performance and simplify design. Refer to the [Technical Documentation - Separating the I/O Thread from the Parse Threads](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Technical-Documentation#technical-details-and-iterative-improvements) for more information on this iterative design process.

### Input Queue Implementation
The input queue is implemented using the ```ptr_queue``` class found in ```queue.h``` in the Vowpal Wabbit repository. We chose to eventually use ```ptr_queue``` for the input queue because ptr_queue is efficient, well-designed, and most importantly thread-safe. Also, the queue of examples to be used by the learner uses a ```ptr_queue```, so using it for the input queue helps maintain consistency in different parts of the code.

1) 
2) 