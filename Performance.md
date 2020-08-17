## Vowpal Wabbit's Performance for Different Numbers of Parse Threads

### Chart of VW Performance with Different Numbers of Threads
![Chart of VW Performance with Different Numbers of Threads](https://github.com/cassmarcussen/vw_parallelized_parsing_wiki/blob/master/PerformanceDiagram.png)

## Description of Performance

write about: 1-2 threads increase + solution
3-6 threads same perf as baseline
7-10 threads increase in perf
after, plateau (optimized use of resources, can't get better perf)


## Notes about Hardware Specifications for Performance Metrics
The chart and comments about Performance are all based on performance metrics taken from a computer with the following hardware specifications: Mac 10.14.6 with 4 physical cores, 8 logical cores

To create the chart above, I ran VW 4 times, for the baseline (unmodified, original) VW code and for each number of parse threads (1 through 10) on the modified VW code for this project. I took the average of the 4 runs for each of these specifications and plotted it in the chart seen above. The conclusions and comments about Performance are based on this process for measuring performance.
