#Shuffled Binary Search wiki

I have not seen many cases where binary search turned out to be a performance issue, but it was pointed out to me at some point that reorganizing a sorted array could help cache performance.

The performance improvement of a shuffled binary search over a regular binary search could be as good as around 30% - 50%, assuming that neither version of the array is already in the cache and the array is sufficiently large. Comparing with std::map (default allocator, red-black node tree lookup), a binary search is around twice the speed of std::map lookups.

To summarize things, this is a way to improve the performance of looking up a key. Make sure that searching really is a bottleneck, try using xperf in windows or instruments on OSX to determine need.

The reason for implementing this was that shuffling a sorted array in-place was an interesting problem to solve.

###Examples where shuffled binary search have been used:
 - Looking up a skeleton joint index by name (from a script or similar, or in cases where the joint name is hardcoded but can apply to any rig)
 - Glyph information lookup for fonts with carefully selected international characters (codes 0x20 - 0xbf stored in an array, but codes 0xc0 - 0x10ffff stored sparsely and looked up as a key)
 - Localization string tables.

###Other examples of optimizing key/value lookup:
 - In a shader selection system a string was generated and then hashed that contained the shader variation expressed as digits (for example "1021" would indicate (param[0]=1, param[1]=0, param[2]=2, param[3]=1)). The hashed string was used in a map lookup. Instead of searching at all, knowing the range of each selection (normally 0 or 1, some values could go higher) the selection could instead be expressed as a reasonably ranged value and the pointers to shaders could be stored in an fairly compact array.

