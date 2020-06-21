## Diagram of the IO thread and a Single Parse Thread

Below is a diagram of the separation of the IO thread from the Parse thread. Previously, instead of popping from a queue containing input lines, the parse thread would access the _readto_ method in io_buf.h directly. Separating the retrieval of the input from the parsing of the input allows for the two processes to occur in parallel. This may result in an improvement in timing, and it makes more logical sense to extract the IO retrieval process from the parsing process, since the two are separate tasks.

![Diagram of IO and Parse Thread](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/I_O%20Thread%20Diagram.png)

## Diagram of the Objects and Ownership in separating the IO thread from Parse Threads

Below is a diagram of the objects and ownership in the code, both before and after the change in the code to separate the IO thread from the parse threads. Instead of referencing the _readto_ function of the io_buf directly, the parser now contains an object in it, the IO State, which has functions which handle the calling of _readto_ and thus the retrieval of input. These functions may be called in parallel to the parsing processes.

![Parser Ownership Diagram](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/I_O%20Thread%20Object%20Ownership%20Diagram.png)