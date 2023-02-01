## First step: MLFQ

To implement MLFQ scheduler in xv6, some information to help MLFQ is needed.

a. structure proc in proc.h (lv of queue, tick)   
Every process needs information about the level of the feedback queue(lv of queue).
In addition, to implement time quantum and time allocation, every process needs information about the amount of time(tick) spent in a certain level of queue.


b. in proc.c (total_ticks_MLFQ)    
Scheduler needs information about the amount of time total_ticks_MLFQ spent in MLFQ scheduling
to implement boosting.

I'll implement MLFQ scheduler in way below:   

a. While setting up first user process, inti info about total_ticks_MLFQ.    

b. When every process is created, init info about lv of queue and tick for each process.    

c. Scheduler chooses the next process that is ready from the MLFQ.    
In c, If any process is found in the higher priority queue, a process in the lower queue cannot be selected until the upper level queue becomes empty.    
Also, in this progress, if processes ar in same priority queue, the process which has low (tick%time quantum) is selected.(for time quantum policy)    

d. After scheduler come back after switch and before selecting new process, adjust info about MLFQ for current process.     
By adjusting info after switch, we can prevent "Game the scheduler".(Whether the process yields or not is treated the same.)     
In d, first, increase tick for the process and increase total_ticks_MLFQ.   
Then, check whether lv of queue about the process should be changed.    
If so, change the lv and reset tick to 0.

e. After adjusting, if total_ticks_MLFQ is above 100, reset total_ticks_MLFQ to 0, and all runnable process reset lv of queue to highest priority and tick to 0.(for boosting policy)   

## Second step: Combine the stride scheduling algorithm with MLFQ    

To combine the stride scheduling algorithm with MLFQ, some information is needed.    

a. structure proc in proc.h (mode_scheduler, CPU_share,Pass)    
Every process needs info about whether the process belongs to MLFQ or Stride.    
The processes belonging to stride needs info about a certain amount of CPU share and Pass.    
Pass means cpu_time a process use in Stride mode.      

b. in proc.c (total_CPU_share_Stride ,Pass_MLFQ,Pass_Stride)    
Scheduler needs information about the amount of total CPU share for Stride scheduling
to implement max_CPU_share for Stride scheduling.    
Pass_MLFQ means CPU time during MLFQ scheduling.   
Pass_Stride means CPU time during Stride scheduling.   
(In addition, when adjusting info about MLFQ, adjusting Pass_MLFQ also occurs.)    


I'll combine the stride scheduling algorithm with MLFQ in way below:  

a. While setting up first user process, inti info about total_CPU_share_Stride,PASS_Stride,PASS_MLFQ. 

b. When all processes are spawned, the scheduler is initially in MLFQ mode.     

c. When the process is changed from MLFQ to Stride   
if total_CPU_share_Stride + CPU_share for new process is lower than 80%,      
init info about Pass and set mode_scheduler and increase total_CPU_share_Stride.    
if not, throw an exception.    

// Similar logic (like c) is required when trying to change CPU shares.  

d. Scheduler chooses mode which is MLFQ or Stride.    
HOW?? By comparing Pass_MLFQ and Pass_Stride.   
Threat MLFQ scheduling and Stride scheduling as two big process in Stride scheduling.    
Pass_MLFQ and Pass_Stride are considered passes of their respective processes.    
And (100% -total_CPU_share_Stride) and total_CPU_share_Stride are considered strides of their respective processes.

e. if scheduler choose stride mode, chooses the next process which is ready from Stride.

f. After scheduler come back after switch and before selecting new process, revaluate Pass(about current process_PASS,PASS_MLFQ and PASS_Stride).

In addition, if total_CPU_share_Stride = 0, 
then reset Pass_MLFQ and Pass_Stride and "process f" should not be triggered.      
// To avoid discrepancies with actual CPU usage.    

g. Before Stride process is terminated, revaluate total_CPU_share_Stride     
