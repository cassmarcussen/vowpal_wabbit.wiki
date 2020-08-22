## Motivations for the New Features
### Separate I/O Thread
This feature involved separating the retrieval and storing of input from the input file into its own thread. Previously, this process was encompassed in the single parse thread's flow. 

There are three main motivations for this change: 
- _Compatibility with Multithreaded Parser Change:_ The I/O component must be single-threaded. Since we are multithreading the parser, keeping the I/O retrieval process within the parsing process essentially multithreads the I/O retrieval. Therefore, we pull out I/O retrieval into its own thread.
- _Logical Design:_  Logically, the I/O retrieval and the parsing are two separate processes. Therefore, it is best to separate these two parts so they can operate separately. With this change, we now also have a clear and small interface between the I/O reader and the parser. We can then change one component with really no impact on other processes.
- _Performance:_ With this change, the I/O thread and the parse thread can operate in parallel. While input is still being read in from the input file, on another thread, input which has already been read can be parsed.

### Multithreaded Parser
When the parsing component is started from the main method in the VW code, previously a single thread was created to run the main parse loop and parse the lines of input as examples. However, when the parsing component is now started from main, a vector of threads is created, each of which runs the main parse loop. This vector of threads is of default size 1, and the vector's size can be specified on the command line by the user. Each thread in the vector parses lines of input as examples, adding to the queue of ready examples in the correct order. 

The following are the main motivations for this change:
- _Performance:_ With this change, different lines of input can be parsed as examples in parallel. This can result in an increase in performance because of the benefits of parallel threads for timing. 
  - Reduces Bottlenecks: This change reduces bottlenecks, as VW currently uses a single parse thread and a single learner thread, and parsing is often the bottleneck. 
  - Better Utilize Resources: Extending the parser to support many threads will allow us to better utilize resources. By parallelizing the parser, the learner can therefore be more efficient at what it does
- _Good design:_ Since the parsing of different lines of input is unrelated between lines, it is good design to allow these processes to take place in parallel when it is unnecessary for them to take place in series.
- _Giving the user more options:_ Since the user can specify the number of parse threads through the command line option _--num_parse_threads_, this feature gives the user more options in how they specify the execution of the program they run. This gives VW an extra layer of flexibility and customization for the user.

## Diagram of the Input-Parse-Learn Flow - Before and After 

Below is a diagram of the flow of input to parsing to learning in the VW code before and after separating the I/O to its own thread and multithreading the parser.

![Parser Ownership Diagram](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/Before_After%20input_parse_learner%20flow%202.0.png)