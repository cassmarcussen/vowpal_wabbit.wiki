## Navigating the "In-Depth Look at Design Changes" Section
The wiki pages within the "In-Depth Look at Design Changes" are intended to help users and maintainers learn more about the specific processes executed and function calls made for the components modified for the Parallelized Parsing project.

This section includes the following sub-pages, to assist in learning about each component individually:
- [Separate IO Thread from Parse Threads](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Separate-IO-Thread-from-Parse-Threads) - this wiki page gives an in-depth look at the design changes for separating the I/O thread from the parse threads.
- [Multithreaded Parser](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Multithreaded-Parser) - this wiki page gives an in-depth look at the design changes for multithreading the parser component of VW, including how the original datafile ordering is maintained in the examples.

These pages focus on the in-detail specifications of how each of these design changes was implemented. They also include detailed visualizations of how each component works. On this main page for the "In-Depth Look at Design Changes", we focus on how the VW flow changed on a macro-level for the Parallelized Parsing project, and some of the main motivations for the two main design changes of this project.

## Before and After Diagrams of the VW Flow 
Below is a diagram of the flow of input reading, parsing, and learning in the VW code before and after separating the I/O to its own thread and multithreading the parser. As this diagram indicates, in the modifications to VW made for the Parallelized Parsing project, there was an emphasis on modularization, or separating out independent processes into their own modules. In the default case of one parse thread, there is one new thread created in the flow of VW after the modifications made for the project. This is the I/O thread, which reads in lines from the input file in sequence and adds them to an “io lines queue”.

If the user specifies that VW should use more than one parse thread, then in the ‘after’ diagram, the section labeled “Parsers” will have more than one parse thread, corresponding to the number of parse threads specified to use.

The ML engine, also referred to as the learner, largely remains unmodified, except for the function ```get_example```, which is modified so that the learner must wait for the next example in the “example queue” to be parsed before using it to learn.

![Parser Ownership Diagram](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/Before_After%20input_parse_learner%20flow%202.0.png)

## Motivations for the Design Changes

The abstract for this project gives an overview of the motivations of the project. Refer to the [Technical Documentation - Motivations ](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Technical-Documentation#motivations) section for the abstract. The following content will focus on the motivations for the individual design changes made.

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
