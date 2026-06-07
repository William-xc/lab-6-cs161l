I cut off the amount of total accesses to 10,000 because I was using a container for linux on my mac. Everything I would run the test to get the results, for some reason, the test would never finish and it seemed like it was in a infinite loop when it was converting code. My laptop got really hot really fast so I decided to kill the execution and I found that the result file was over 13 GB. This was a major problem that I didn't know how to fix. So I just limited the amount of the accesses to 10,000. 

I believe the configuratoin that is the most optimal is with a cache size of 4096 bytes, with a 4 way set associativity, and using the LRU policy. I think this configuration balances processing performance against the cost of running it.

When looking at the graphs, I see that when you upgrade from 1024 bytes to 2048 bytes, there is a sharp decrease in miss rates across all configurations. The move from 2048 to 4096 bytes yields a signifcat reducation as well. However, if you were to double the byte size agian to like 8192 bytes or 16384 bytes, there is a marginal performnace increase but the amount of extra power that is needed seems to result in an overall diminishing return. 

Along with this, moving from a 1 way or direct mapped cache to a 2 way or 4 way associative cache lowers the amount of conflict misses as seen by the graph. 

In the context of replacement policy, I saw that LRU seems to beat FIFO most of the time or have very simialr results. Over the test, LRU showed a lower overall average miss rate becuase it uses temporal locality, whereas FIFO just blindly does it. 

hello.c seemed to consistinely have a lower miss rate compared to hello.cpp. I beleieve this has to do with how C++ uses standard libraies, objetcs and stream state architexture like "std::cout"

As for matrix row vs matrix col, I notice that matrix row seems to have a much lower miss rate compared to matrix col. This may have to do with how the data is already stored. C arrays are stored in row major order so this makes sense that matrix row will have a much better performance.

Here are some picture of graphs

<img width="1600" height="1173" alt="Replacement policy performance" src="https://github.com/user-attachments/assets/830a0dde-ced1-4090-ae39-e6af10a00b31" />

<img width="1600" height="1174" alt="Impact of cache associativity" src="https://github.com/user-attachments/assets/55faedfb-32ea-426e-b010-c4aa2f591536" />

<img width="1600" height="1174" alt="impact of cache size" src="https://github.com/user-attachments/assets/3ae38610-c5a9-428f-a753-a73f5bf4b25c" />


