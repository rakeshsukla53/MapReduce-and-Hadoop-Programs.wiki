# Design Patters for Hadoop and Map Reduce 

**1- Filtering Patters**
> - Sampling 
> - Top N
Simple Filter, Bloom Filter and Sampling

Bloom Filters <A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom in 1970, that is used to test whether an element is a member of a set. False positive matches are possible, but false negatives are not, thus a Bloom filter has a 100% recall rate. In other words, a query returns either "possibly in set" or "definitely not in set". Elements can be added to the set, but not removed (though this can be addressed with a "counting" filter). The more elements that are added to the set, the larger the probability of false positives>
Simple Filter
Bloom Filter 
Sampling 
Random Sampling 

**2- Summarization Patterns**
- Counting
- Min/Max
- Statistics
- Index

Find count , max/min , first and last, mean
Reverse Index .
It really helps in searching
Data is spread out across the datanodes.** https://www.pinterest.com/pin/429953095652401912/ **
Combiners are extremely important because it improves the overall efficiency of the whole hadoop. If you can combine your results then the reducer has to work on a very small data set.

**3- Structural Patterns**
- Combining data sets

**https://www.pinterest.com/pin/429953095652402084/** If you can categorize your hadoop problem into one of the following three categories then it is really easy to take a first step and write the map reduce programs.





