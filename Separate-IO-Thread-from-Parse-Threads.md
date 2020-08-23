## Diagram of the I/O Thread and a Single Parse Thread

Below is a diagram of the separation of the IO thread from the Parse thread. 

Previously, instead of popping from a queue containing input lines, the parse thread would access the _readto_ method in io_buf.h directly. Separating the retrieval of the input from the parsing of the input allows for the two processes to occur in parallel. As described in the [“An In-Depth Look at Design Changes”](https://github.com/cassmarcussen/vowpal_wabbit/wiki/An-In-Depth-Look-at-Design-Changes#separate-io-thread) wiki page, the benefits of separating the IO thread from the Parse threads is elaborated on. These include necessity in order to multithread the parser, as well as benefits for having a modular design and improving performance.

![Diagram of IO and Parse Thread](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/I_O%20and%20Parse%20Thread%20Diagram%202.0.png)

This wiki page will elaborate on each step of the process described above. 

### Flow of steps on the IO thread
