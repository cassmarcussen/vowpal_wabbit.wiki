## Vowpal Wabbit's Performance for Different Numbers of Parse Threads

### Chart of VW Performance with Different Numbers of Threads
The following is a chart of Vowpal Wabbit’s performance for different numbers of parse threads. As the chart demonstrates, for increasing numbers of threads, we see an improvement in performance. At a certain thread count, the new Vowpal Wabbit code and design surpasses the performance of the unmodified baseline Vowpal Wabbit code. This is a great indication that the prototype created for the Parallelized Parsing project of the multithreaded parser and separate I/O reading thread can give improvements in performance if integrated into the main code base of Vowpal Wabbit.

![Chart of VW Performance with Different Numbers of Threads](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/PerformanceDiagram.png)

#### How the Chart was Created

To create the chart below, I ran Vowpal Wabbit 4 times, for the baseline (unmodified, original) VW code and for each number of parse threads (1 through 10) on the modified VW code for this project. Each specification was run on the same input file, which consists of roughly 1 million lines of input. I took the average of the 4 runs for each of these specifications and plotted it in the chart seen above. The conclusions and comments about Performance are based on this process for measuring performance.

The reason we see a plateau at 3 to 6 threads in the timing is likely because of the small number of sample times taken to generate this chart. We expect that if we took a significant amount more of timings, this curve would converge to a natural curve. With only 4 sample times taken, this plateau  is likely caused by the file I/O and the user I/O, since these have very high timing variance. With more sample timings taken, the high timing variance for file and user I/O would converge to more of an average and a more natural curve would result.

The reason only 4 times were used and averaged to create this chart was because running VW on the input file with 1 million lines of input is cost and time-intensive. However, running VW on this very large input file with 1 million lines of input is the best way to highlight the differences in performance and timing for different numbers of threads. The trade-off between using a very large input file and running VW more times resulted in the decision to run VW 4 times. If we ran VW 50 times on the very large input file, for example, we may see a more natural curve.

## Description of Performance

write about: 1-2 threads increase + solution
3-6 threads same perf as baseline
7-10 threads increase in perf
after, plateau (optimized use of resources, can't get better perf)


## Notes about Hardware Specifications for Performance Metrics
The chart and comments about Performance are all based on performance metrics taken from a computer with the following hardware specifications: Mac 10.14.6 with 4 physical cores, 8 logical cores.
