
## Motivations
The motivations are well summarized by the Abstract for this project:

Modern machines often utilize many threads to achieve good performance. Currently, VW uses a single thread to read in and parse input, and a single thread to learn. The parse thread presents a bottleneck, slowing down VW as a whole. By extracting the input reading into a separate thread and extending the parser to support many threads, VW can better utilize resources, achieve better performance, and have an improved design by separating logical components into independent modules. This project focuses on improving performance and design for the text input format, and also ensures compatibility with the cache input format.

## Major Design Changes

### Separating the I/O Thread from the Parse Threads
The first goal major design change we made for the Parallelized Parsing project was separating the I/O Thread from the Parse Threads. Before making this design change, the parser component controlled the reading and the parsing of the input. After this change, a separate component now controls the reading of the input, and the parser controls only the parsing of lines of input into examples. The reading of the input is now on a separate thread, which we will call the “I/O Thread”.

The primary reason why we made this design change is because it’s a necessary step in multithreading the parser. This is because, as we multithread the parser, the reading of lines of input from the input file needs to remain single threaded. This is because file I/O in C and C++ is not thread-safe. So, if we implemented a multithreaded I/O reader, we would need to lock the functionality that reads from the input. However, the entire functionality of the I/O reader is reading from the input, so everything would be locked in the functions running in parallel. This replicates the same process of reading lines in series, with added costs and complications because of the locks and thread creation and destruction. Therefore, we must separate out I/O reading into its own thread to avoid this messy, unnecessary situation.

Making this design change has other important secondary benefits. Please see the [An In-Depth Look at Design Changes](https://github.com/cassmarcussen/vowpal_wabbit/wiki/An-In-Depth-Look-at-Design-Changes#separate-io-thread) wiki page to learn more about these benefits, which include performance benefits and modularization of the code related to input reading and parsing.

#### Technical Details and Iterative Improvements
To accomplish the goal of separating out the I/O thread from the parse threads, we must do the following: 
- Spawn a thread for reading I/O, for different types of input
- Add to a shared data structure from the I/O thread
- Read from the shared data structure from the parse threads

In our initial design of this feature, a queue data structure from the standard C++ library was used for the shared “io lines queue” between the threads. Special push and pop functions were implemented using locks and mutexes in order to support adding to and reading from this “io lines queue” from different threads. One of the main reasons for using a queue from the standard C++ library was because working on this component was the main way I gained intuition and understanding of multithreading concepts in C++. The approach was one aimed at learning the fundamentals of multithreading in C++ in the initial design.

However, this design was later changed to so that the “io lines queue” was built using the ptr_queue data structure implemented in the VW repository. The main reason behind this was performance and avoiding lock contention. When I thought more critically about improving performance in the later stages of working on the Parallelized Parsing project, my mentor ([Peter Chang](https://www.microsoft.com/en-us/research/people/petchang/)) helped me to understand why I was experiencing a performance decrease with my current implementation. We found out that this was due to lock contention taking place in the function that reads features from a line of text input, because of a call it was making to the special pop function I created for the shared “io lines queue”. Using this piece of information, we decided to refactor the code related to the “io lines queue”, removing two classes I had originally created in this implementation and using pre-existing thread-safe data structures in the VW code. 

For a diagram of the design of this feature, refer to the wiki page on [Separating the IO Thread from the Parse Threads](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Separate-IO-Thread-from-Parse-Threads).

Making this design change to use a ptr_queue for the “io lines queue” resulted in the performance increase for higher thread numbers we see, which is described in the [Performance wiki page](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Performance).

### Multithreading the Parser Component
The second, and primary, major design change we made for the Parallelized Parsing project was multithreading the parser component of Vowpal Wabbit. Before making this change, the parser component was single-threaded. It read in one line of input at a time (for the text input format), parsing this line into an example and pushing it to the “examples queue” for the learner to learn with. After this change, the user can specify that Vowpal Wabbit should use multiple parse threads. If “n” parse threads are specified to be used by the user on the command line, then a vector of “n” parse threads will be created. Each parse thread will take in a line of example in parallel, and parse a line into an example and push it to the “examples queue” for the learner to learn with.

This design change was motivated primarily by performance. Vowpal Wabbit is known for being an incredibly fast machine learning system. The parser is a bottleneck, slowing down Vowpal Wabbit overall and restricting the system from achieving faster performance. By multithreading the parser, we allow processes which are logically separate from each other to happen in parallel. This improves the performance of Vowpal Wabbit.

This design change also has arguable benefits for design, since it follows the principle of modularizing the code so that separate components and processes are logically separated. It also gives the user more choice, allowing Vowpal Wabbit to be used flexibly and to their preferences. Please see the [An In-Depth Look at Design Changes](https://github.com/cassmarcussen/vowpal_wabbit/wiki/An-In-Depth-Look-at-Design-Changes#multithreaded-parser) wiki page to learn more about these benefits.

#### Technical Details and Design
To accomplish the goal of separating out the I/O thread from the parse threads, we must do the following: 
- Spawn threads for parse jobs, based on a command-line option
- Communicate between the I/O, parser, and learner threads (in terms of waiting for processes that each thread depends on)
- Ensure original ordering in datafile is preserved

The first of these steps required changing the functions that create and destroy the parse threads, so that a vector of parse threads is used for the parsing component of VW instead of a single parse thread. The second of these steps required the careful use of condition variables, locks, and mutexes.

The third of these steps, ensuring the original ordering of the datafile is preserved, involved a series of thoughtful design decisions. The technical design is described in the section below.

For a diagram of the design of this feature, refer to the wiki page on the [Multithreaded Parser](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Multithreaded-Parser).

### Ensuring the Ordering of the Datafile is Maintained in Example Queue
Before the design changes we have made for the Parallelized Parsing project, the parsing component of VW would read in one line of input at a time, parsing it and then adding it to the “examples queue” for the learner to use to learn with. However, when we multithread the parser, with our design each parse thread takes a line of input from the “io lines queue” that the IO thread adds to. However, because each thread is running in parallel, minor timing discrepancies could cause the parsing processes on different threads to take different amounts of time. Therefore, if we take lines of input in on different threads, parse them, and then add them to the “examples queue”, the parsed examples could be in a different order from the original lines of text input. This could result in incorrect or unexpected output being produced.

To resolve this problem, we thought carefully about the following solution. As soon as a line of input is popped form the “io lines queue” on a parse thread, an empty and unparsed example is added to the “examples queue” atomically. A flag indicating that this example is not parsed is set. Once the example is parsed, a flag indicating that the example is parsed is set. In parallel, the learner thread pops an example from the “examples queue”. Instead of using it to learn right away as before, the learner thread must wait until the example is parsed. This is accomplished using condition variables. Then, once this flag is set, the learner can use the example to learn.

This ensures original ordering of the datafile because, as soon as a line of input is parsed, a spot in order is reserved for it on the “example queue”, since the process of popping a line of input from the “io lines queue” and pushing an unparsed example to the “examples queue” is atomic. The learner thread waits until the first unused example in the queue is parsed, so even if the second example is parsed for example, until the first example is parsed the learner must wait. Therefore, the learner learns with examples ordered correspondingly to the order of the lines of input from the input file.

Even though the learner must wait for the examples in order, even if later examples are done being parsed before earlier examples, this implementation could save us time with performance because, as soon as the earlier examples are popped and used by the learner, the later examples can also be popped and used immediately because the process of parsing lines into these examples has already been executed.

For an animation of how datafile ordering is maintained, please refer to the wiki page [Multithreaded Parser - Animation of How Datafile Ordering is Maintained](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Multithreaded-Parser#animation-of-how-datafile-ordering-is-maintained).

## How Each Component Fits Together
Before the design changes, lines of input from a text input file were read in and parsed by the parsing component of VW. In other words, the single-threaded VW parser contained inside of it a Processing I/O component, which then passed a line of input to the parser it was in. Parsed examples from these lines were added to an “example queue”. On a different thread, the ML engine (otherwise referred to as the learner) would pop examples from the “example queue” and use them to learn.

After the design changes, on a separate I/O thread, lines of input from a text input file are read in and added to an “io lines queue”. On separate parse threads (however many are specified by the user of VW), these lines of input are popped from the “io lines queue”. A slot on the “examples queue” is atomically reserved, and the parse threads parse the lines into examples. On a separate thread, the ML engine pops an example, waits until the example is parsed, and uses this example to learn, for each example.

For a before-and-after diagram of how each component fits together in the reading of input, parsing, and learning, refer to the wiki page [An In-Depth Look at Design Changes - Before and After Diagrams of the VW Flow](https://github.com/cassmarcussen/vowpal_wabbit/wiki/An-In-Depth-Look-at-Design-Changes#diagram-of-the-input-parse-learn-flow---before-and-after).

## Details about Functions
To learn more about the details of functions created and called for the design changes, refer to the following wiki pages: 
- [Separate IO Thread from Parse Threads](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Separate-IO-Thread-from-Parse-Threads)
- [Multithreaded Parser](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Multithreaded-Parser)

These pages provide visualizations and a more in-depth overview of the specific processes executed for each of these design changes.

## Remaining Technical Problems
The following describes what we need to do to turn our prototype into a fully realized implementation. Since the goal of the Parallelized Parsing project was to make the parsing process work efficiently in a multithreaded format for text input, some of the work for making an efficient and functional parsing implementation of the cache and JSON input formats was out of the scope of this project and must still be worked on before merging the changes made this summer.

### Get all 3 input types working efficiently
As of now, the state of the input types for VW is: 
- Text input: Works and is efficient
- Cache input: Works (as single-threaded) but is not efficient
- JSON input: Not yet supported

Significant work still must be done to ensure that the cache and JSON input are both supported and efficient.

#### Cache input

The difficulty with the cache input is that this input is of binary format. Therefore, as opposed to the ascii input (text and JSON), there is no end-of-line delimiter to tell us the end of the section of input that should be converted to one example. Therefore, to know how much input to read and parse into one example, we have to actually parse the input used for one example. Therefore, we will not be able to push in chunks of input each corresponding to one input for the cache format, with the current framework established. Instead, we push in all of the binary input file to the io lines, and read and parse the beginning of the input into one example. We push the unparsed part of the input back into the io queue, so that we can mirror the process of using the reader processes and the parse dispatch loop with the text input format’s process.

The issue with this process for cache input is that the process we have implemented is slow and redundant. Cache input is known for its superb performance, and we must make sure that our changes to the input reading and parser do not get in the way of this.

#### JSON input

The difficulty with the JSON input is that one line of input may have multiple examples to parse from it. This is opposed to text input, where one line of input corresponds to exactly one example to parse and use to learn. Therefore, we need to be able to reserve the correct amount of examples in the ready examples queue, since this will be variable for JSON input. We would need to have a way of storing the correct amount of examples in our ready examples queue.

Our plan to make it work is as follows. For each line of input, we now must handle a vector of examples that will be created, not just one example (since we are given a vector of examples as the result of using JSON input). We plan to transform the ready_examples_queue in the parser component of VW from a queue of examples to a queue of vectors of examples. This will guarantee compatibility with the JSON input and also ensure that the ordering of the examples corresponds to that in the datafile.

### Improve Performance for Low Thread Counts
As described in the wiki page on [Performance](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Performance), for low thread counts, the performance is suboptimal as compared to the unmodified baseline VW code. This is because the design changes for the Parallelized Parsing project introduce additional steps which have a time cost, but the benefits of the multithreaded parser for performance are not fully utilized.

Since the default for the number of parse threads is 1 thread, it is important that we find a way to have the baseline time for VW for 1 thread. We propose that, for one thread, the unmodified VW structure of reading and parsing input on a single thread is used. This is because the additional steps that are costing time particularly arise in the creation, use, and destruction of a separate I/O thread (which is needed for the multithreaded parser). Therefore, with this improvement, if 1 thread is defaulted to or specified, the previous VW code structure is used, but for higher thread counts the modified VW code for this project is used.

Unfortunately, this approach would still leave 2 threads as having a suboptimal performance, since the additional steps introduce a time cost that outweigh the benefit of having 2 parse threads for performance. With this approach, we leave it up to the user to decide the number of threads that is best for them to use, based on performance metrics they find on the wiki page and generate themselves. Using the resources we provide, we intend to provide the user with sufficient information to make an informed decision about the number of parse threads to specify based on performance.
