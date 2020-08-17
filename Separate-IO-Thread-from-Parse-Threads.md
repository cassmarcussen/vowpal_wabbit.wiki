## Diagram of the I/O Thread and a Single Parse Thread

Below is a diagram of the separation of the IO thread from the Parse thread. Previously, instead of popping from a queue containing input lines, the parse thread would access the _readto_ method in io_buf.h directly. Separating the retrieval of the input from the parsing of the input allows for the two processes to occur in parallel. This may result in an improvement in timing, and it makes more logical sense to extract the IO retrieval process from the parsing process, since the two are separate tasks.

![Diagram of IO and Parse Thread](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/I_O%20and%20Parse%20Thread%20Diagram%202.0.png)