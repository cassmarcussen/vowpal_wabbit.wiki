## Vowpal Wabbit's Performance for Different Numbers of Parse Threads

### Chart of VW Performance with Different Numbers of Threads
The following is a chart of Vowpal Wabbit’s performance for different numbers of parse threads. As the chart demonstrates, for increasing numbers of threads, we see an improvement in performance. At a certain thread count, the new Vowpal Wabbit code and design surpasses the performance of the unmodified baseline Vowpal Wabbit code. This is a great indication that the prototype created for the Parallelized Parsing project of the multithreaded parser and separate I/O reading thread can give improvements in performance if integrated into the main code base of Vowpal Wabbit.

![Chart of VW Performance with Different Numbers of Threads](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/PerformanceDiagram.png)

#### How the Chart was Created

To create the chart below, I ran Vowpal Wabbit 4 times, for the baseline (unmodified, original) VW code and for each number of parse threads (1 through 10) on the modified VW code for this project. I used the ‘time’ specification on the command line to get the time to run VW overall for each specification. Each specification was run on the same input file, which consists of roughly 1 million lines of input. I took the average of the 4 runs for each of these specifications and plotted it in the chart seen above. The conclusions and comments about Performance are based on this process for measuring performance.

The reason we see a plateau at 3 to 6 threads in the timing is likely because of the small number of sample times taken to generate this chart. We expect that if we took a significant amount more of timings, this curve would converge to a natural curve. With only 4 sample times taken, this plateau  is likely caused by the file I/O and the user I/O, since these have very high timing variance. With more sample timings taken, the high timing variance for file and user I/O would converge to more of an average and a more natural curve would result.

The reason only 4 times were used and averaged to create this chart was because running VW on the input file with 1 million lines of input is cost and time-intensive. However, running VW on this very large input file with 1 million lines of input is the best way to highlight the differences in performance and timing for different numbers of threads. The trade-off between using a very large input file and running VW more times resulted in the decision to run VW 4 times. If we ran VW 50 times on the very large input file, for example, we may see a more natural curve.

#### Hardware Specifications
The chart and comments about Performance are all based on performance metrics taken from a computer with the following hardware specifications: Mac 10.14.6 with 4 physical cores, 8 logical cores.

#### Notes about Unmodified Baseline Vowpal Wabbit Version
The unmodified baseline Vowpal Wabbit version used is based on the master branch of [Vowpal Wabbit](https://github.com/VowpalWabbit/vowpal_wabbit/) as of July 2020.

## Description of Performance

As the chart shows, with more threads used, the performance of the modified VW code improves, at some point becoming more optimal than the performance of the unmodified baseline VW code. The description of performance will be broken up by the number of parse threads specified.

#### 1 to 2 Threads
For 1 to 2 threads, there is a suboptimal performance time as compared to the unmodified baseline VW code. This is because our design changes for the Parallelized Parsing project introduced additional steps, including the creation of a separate I/O thread, that were necessary to multithread the parser. These additional steps take time. However, the performance benefits of multithreading the parser are not fully utilized with 1 to 2 threads. Therefore, the increase in time from the additional steps outweighs the performance benefit that multithreading gives.

Since performance is so critical for Vowpal Wabbit, and since one thread is the default amount of parse threads specified, in order to turn the prototype created for the Parallelized Parsing project into a fully realized implementation, we must improve performance for low thread counts. The remaining work and solutions to this issue are described in the wiki page for [Technical Documentation - Remaining Technical Problems](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Technical-Documentation#improve-performance-for-low-thread-counts).

#### 3 to 6 Threads
For 3 to 6 threads, the performance of the modified VW code with the design changes from the Parallelized Parsing project is similar to the performance of the unmodified baseline VW code. As described above in the [“How the Chart was Created”](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Performance#how-the-chart-was-created) section of this wiki page, the plateau for this chart is likely due to the low number of sample timings taken for Vowpal Wabbit and the high timing variance of file I/O and user I/O. This section dives further into the trade-offs considered and decision to take 4 sample timings to create this chart.

We are seeing an improvement in performance as compared to 1 and 2 threads because the benefits of multithreading the parser are being utilized more, and this benefit in timing is balanced with the increase in timing that the additional steps in our design changes introduced.

#### 7 to 10 Threads
For 7 to 10 threads, the performance of the modified VW code with the design changes from the Parallelized Parsing project is improved as compared to the unmodified baseline VW code. This is because, at this point, all of the benefits of multithreading the parser are being utilized. Processes can happen in parallel wherever possible, and resources can also be utilized in parallel.

For 8 or more threads, the modified VW code runs in 66% of the time of the unmodified baseline VW code, i.e. a 34% improvement in performance. This is an indication that multithreading the parser has performance benefits that can improve VW’s ability to run faster overall.

#### 11+ Threads
After 8 or more threads, we see a plateau in the runtime of VW with the modified code for the Parallelized Parsing project. This is because my Mac’s system is probably hitting its saturation point at around 8 threads. At this point, there is enough work that a CPU core is always busy with some process. So, beyond 8 threads, we will have more and more threads that are simply waiting to get scheduled in, and more than 8 threads will not improve performance any more. Instead, performance plateaus and all greater numbers of threads will have a roughly 34% improvement in performance. 

The chart generated on this wiki page stops at 10 threads because of this plateau, which would show that all greater thread counts have the same performance time as around 8 threads.