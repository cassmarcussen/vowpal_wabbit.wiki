## Diagram of the I/O Thread and a Single Parse Thread

Below is a diagram of the separation of the IO thread from the Parse thread. 

Previously, instead of popping from a queue containing input lines, the parse thread would access the _readto_ method in io_buf.h directly. Separating the retrieval of the input from the parsing of the input allows for the two processes to occur in parallel. As described in the [“An In-Depth Look at Design Changes”](https://github.com/cassmarcussen/vowpal_wabbit/wiki/An-In-Depth-Look-at-Design-Changes#separate-io-thread) wiki page, the benefits of separating the IO thread from the Parse threads is elaborated on. These include necessity in order to multithread the parser, as well as benefits for having a modular design and improving performance.

![Diagram of IO and Parse Thread](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/I_O%20and%20Parse%20Thread%20Diagram%202.0.png)

The following content of this wiki page will elaborate on each step of the process described above. 

### Flow of steps on the IO thread

The IO thread essentially reads from the input file and adds the lines of input to the input queue, for the parser to pop from and parse to examples, for each line of input.

In the diagram above, the while loop on the IO thread (“While we have input left to iterate through”) is controlled by the output and signalling of the reader function for each type of input. Two input types, text and cache, are supported by the modifications made in the Parallelized Parsing project. These input types must be handled differently in the VW code. This is because of the format of each of these input types and what information these formats tell us. Text input is of ascii form, as is JSON input. For text input, one line of input corresponds to exactly one example to parse. We know this information before parsing the line of input into an example. Therefore, we can properly add each line of input to the input queue one-by-one. However, the cache input is of binary form. We cannot know how much of the binary input needs to be parsed into one example until we actually do this parsing into one example. Therefore, we must add all of the binary input originally into the input queue, and then parse examples from this input and push back onto the input queue, until there is no more of the binary input file left to read and parse.

Therefore, we have implemented the I/O thread’s reading from the input file with different function pointers referenced for ascii input and binary input. The while loop continues in the I/O thread for ascii input until we have 0 bytes left to read, and the while loop halts after originally adding all of the input to the input queue for the binary input format (since we need to parse into an example to know how much to add to the queue and this parsing must be handled in a separate parse thread).

For the step of “read[ing] a line of input”, this is controlled by the ```read_features_string``` function for the text input format and is controlled by the ```read_cached_features``` function for the cache input format.

