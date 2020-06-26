## New Features and Reasons
### Separate I/O Thread
This feature involved separating the retrieval and storing of input from the input file into its own thread. Previously, this process was encompassed in the single parse thread's flow. 

There are three main motivations for this change: 
- _Compatibility with Multithreaded Parser Change:_ The I/O component must be single-threaded. Since we are multithreading the parser, keeping the I/O retrieval process within the parsing process essentially multithreads the I/O retrieval. Therefore, we pull out I/O retrieval into its own thread.
- _Logical Design:_  Logically, the I/O retrieval and the parsing are two separate components. Therefore, it is best to separate these two parts so they can operate separately.
- _Performance:_ With this change, the I/O thread and the parse thread can operate in parallel. While input is still being read in from the input file, on another thread, input which has already been read can be parsed.

### Multithreaded Parser
When the parsing component is started from the main method in the VW code, previously a single thread was created to run the main parse loop and parse the lines of input as examples. However, when the parsing component is now started from main, a vector of threads is created, each of which runs the main parse loop. This vector of threads is of default size 1, and the vector's size can be specified on the command line by the user. Each thread in the vector parses lines of input as examples, adding to the queue of ready examples in the correct order. 

The following are the main motivations for this change:
- _Performance:_ With this change, different lines

## Diagram of the Input-Parse-Learn Flow - Before and After 

Below is a diagram of the flow of input to parsing to learning in the VW code before and after separating the I/O to its own thread and multithreading the parser.

![Parser Ownership Diagram](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/Before_After%20of%20input_parse_learner%20flow.png)