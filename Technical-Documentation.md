
## Motivations
The motivations are well summarized by the Abstract for this project:

Modern machines often utilize many threads to achieve good performance. Currently, VW uses a single thread to read in and parse input, and a single thread to learn. The parse thread presents a bottleneck, slowing down VW as a whole. By extracting the input reading into a separate thread and extending the parser to support many threads, VW can better utilize resources, achieve better performance, and have an improved design by separating logical components into independent modules. This project focuses on improving performance and design for the text input format, and also ensures compatibility with the cache input format.

## Major Design Changes

Say why IO reading needs to be single threaded


## How Each Component Fits Together

## Details about Functions

## Remaining Technical Problems
The following describes what we need to do to turn our prototype into a fully realized implementation.

### Get all 3 input types working efficiently
As of now, the state of the input types for VW is: 
Text input: Works and is efficient
Cache input: Works (as single-threaded) but is not efficient
JSON input: Not yet supported

Significant work still must be done to ensure that the cache and JSON input are both supported and efficient.

#### Cache input

The difficulty with the cache input is that this input is of binary format. Therefore, as opposed to the ascii input (text and JSON), there is no end-of-line delimiter to tell us the end of the section of input that should be converted to one example. Therefore, to know how much input to read and parse into one example, we have to actually parse the input used for one example. Therefore, we will not be able to push in chunks of input each corresponding to one input for the cache format, with the current framework established. Instead, we push in all of the binary input file to the io lines, and read and parse the beginning of the input into one example. We push the unparsed part of the input back into the io queue, so that we can mirror the process of using the reader processes and the parse dispatch loop with the text input format’s process.

The issue with this process for cache input is that the process we have implemented is slow and redundant. Cache input is known for its superb performance, and we must make sure that our changes to the input reading and parser do not get in the way of this.

#### JSON input

The difficulty with the JSON input is that one line of input may have multiple examples to parse from it. This is opposed to text input, where one line of input corresponds to exactly one example to parse and use to learn. Therefore, we need to be able to reserve the correct amount of examples in the ready examples queue, since this will be variable for JSON input. We would need to have a way of storing the correct amount of examples in our ready examples queue.

Our plan to make it work is as follows. For each line of input, we now must handle a vector of examples that will be created, not just one example (since we are given a vector of examples as the result of using JSON input). We plan to transform the ready_examples_queue in the parser component of VW from a queue of examples to a queue of vectors of examples. This will guarantee compatibility with the JSON input and also ensure that the ordering of the examples corresponds to that in the datafile.
