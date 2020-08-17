## How to Use the Multithreaded Capability of VW
To use the multithreaded capability of Vowpal Wabbit, append the following command line argument to the end of your program to execute: 

```--num_parse_threads=[some positive number]```

For example, if you would like to use the file ```train.txt``` to learn with Vowpal Wabbit, and choose to use 6 parse threads, you may do so as follows: 

```vw -d train.txt --num_parse_threads=6```

<hr>

### Other useful wiki pages about how to use the multithreaded parser

For more information about the performance of different number of threads, please refer to the wiki page on performance: [Performance for different numbers of parse threads](https://github.com/cassmarcussen/vowpal_wabbit/wiki/Performance)

For more information about how to use other command line arguments for VW (not ```--num_parse_threads```), please refer to the following wiki page from the main Vowpal Wabbit repository: [Command line arguments for Vowpal Wabbit](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Command-Line-Arguments)