1. What is the difference between shared memory and distributed memory? <br>

distributed memory is when a cores are accessing different memory, for example two processors are accessing memory from separate hard-drives. <br>
It is still distributed memory if the cores are accessing memory from the same hard-drive, but separate process spaces?
Threads for example access the same process memory space. Can separate cores access the same process memory? <br>
I'm realizing I need a refresher on threads and cores.<br>

So what I know is a CPU can have multiple cores. Each core can process 1 statement at a time. Threads are in a program, and I'm assuming that threads allow a multiple cores access to the same process memory space


2. Name 3 applications that benefit significantly from parallel computing <br>

-cryptology <br>
-weather and earthquake prediction <br>
-molecular modeling <br>

3. Describe in English how to calculate the speedup for p processors (processing elements) <br>

speedup is calculated by dividing the time it takes to run a program with 1 processing element (thread) by the time it takes with P processing elements. We can calculate the time for both using N/P where N is the number of slices in the pizza example, or in a program, a subset of a for loop's iterations, and P is the number of processing elements: people eating pizza, or threads.  


4. For scenario 1b in section 0.3, compute the total time, speedup, and efficiency. <br>

N: 4 <br>
P: 2 <br>
Each person gets two slices <br>
It takes 1 minute to work through steps 1-7 <br>
It takes 2 minutes to eat a slice <br>
so it takes 4 minutes + 1 = 5 mins with 2 people and 1 minute + (2 mins per slice * 4 slices) = 9 minutes. <br>
So speedup = 9/5 = 1.8 <br>
and efficiency for P = 2 is calculated by taking the speedup and dividing it by the number of processing elements (P). So we get 1.8/2 = 0.9. To note: a speedup of 2 would have an efficiency of 1. Does this mean for this example, each processing element is 90% efficient? What does that mean? <br>

If a 100% efficiency comes from 9/4.5, 4.5 is half of 9, so the processing elements are reducing the time by half, since there are 2 processing elements each element would need to be processing at 100% of the efficiency of the processing element in the single eater example. We don't reach 4.5 because there is a minute of non-parallel computing. Can efficiency go over 100%? I don't think so, because I believe that would mean two there are two equally fast processing elements, but one is operating faster.

5. Describe a strategy for parallelizing a a loop with N iterations and P processing elements in terms of distributing the iterations across PEs <br>

I'm assuming I want to maximize efficiency, i.e. have 100% efficiency. So whatever time it takes, I want to reduce that time in proportion to the number of processing elements I have. I.e. if I have 2 PEs, then I would try to reduce the time by 2 times; and for another example, if I have 8, then I want to reduce the time by 8 times. <br>