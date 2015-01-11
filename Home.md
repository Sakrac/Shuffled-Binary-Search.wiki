#Shuffled Binary Search wiki

I have not really encountered a case where binary search turned out to be a performance issue, but it was pointed out to me at some point that reorganizing a sorted array could help cache performance.

The performance improvement of a shuffled binary search over a regular binary search could be as good as around 30% - 50%, assuming that neither version of the array is already in the cache and the array is sufficiently large. Comparing a map (default allocator, red-black node tree lookup) is generally on the order of half the speed of a regular binary search (from personal observation).

To summarize things, this is a way to improve performance of looking up a key but searching may not be a major bottleneck, try using xperf in windows or instruments on OSX to determine need.

The reason for implementing this was that shuffling a sorted array in-place was an interesting problem to solve.
