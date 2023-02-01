## First step: Process / Thread

Briefly explain about Process and Thread.    

1.  Process    
     *  Process is a running program.         
     *  Process consists of CPU state and Memory. (Cpu state means registers, and Memory means address space of DRAM.)
2.  Thread    
     *  A thread is a flow of instructions to be executed.      
     *  Every process has at least one thread.
     *  Different threads belonging to the same process share the same memory but have different unique CPU states and stack.


Briefly explain about context switching in both sides.    
  
1.  Context switching between two different processes      
     *  Context switching between two different processes is similar to the situation below.     
          *  While working on a problem a in t practice notes in z desk, want to switch to a state which is solving another problem b in u practice notes in z desk.(The z desk is a small desk where only one practice note can be placed.)
          *  To do thing above, we have to save t notes to the bookshelf and bring u notes from bookshelf to z desk.          
     *  To switch between different processes, we have to save the old cpu state and memory and load the new cpu state and memory.
2.  Context switching between two different threads belonging to the same process.      
     *  Context switching between two different threads belonging to the same process is similar to the situation below.     
          *  While working on a problem a, we have sub problems which are sharing global variables but can be calculated independently.
          *  To do thing above, we should not to save t notes to the bookshelf because global variables are saved in t notes.          
     *  To switch between different threads belonging to the same process, we have to save only the old cpu state and stack,not memory and load the new cpu state and stack.          


## Second step: POSIX thread : Briefly explain about the pthread library.      

`int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *),void *arg);`        
  
*  Create new thread.(used in the process)               
1.  First argument thread is a thread classifier to distinguish from other thread when the thread is successfully created.           
2.  Second argument attr is used to save the type of thread. In general, this argument value is NULL.   
3.  Third arguemnt start_routine is a thread function to be executed by branching.      
4.  Fourth arguemnt arg is the arguments for start_routine.          
5.  Return 0 if created successfully, non-zero otherwise.        

       
`int pthread_join(pthread_t thread, void **ret_val);`            
  
*  Wait for a certain thread to exit. After exit, start my job.(used in the process)                   
1.  First argument thread is a classifier of a certain thread which we will wait for.           
2.  Second argument ret_val is the return value of thread.         
5.  Return 0 if created successfully, non-zero otherwise.        
        
           
`void pthread_exit(void *ret_val);`                  
  
*  Terminate the currently running thread.(used in the thread)                   
1.  First argument ret_val is the return value of thread.           
   
        
 
## Third step: Design Basic LWPOperations for xv6    

Write down your understanding of milestone 2 and milestone 3.   

     *  LWP is the thread which is controlled by PCB(Process Control Block)(PCB regard lwp as process.).
     *  LWP and normal process are different when switching context. 

1.  milestone 2           
     *  Create syscall is used to make a LWP in the process.         
     *  Exit syscall is used to terminate current LWP.
     *  Join syscall is used to wait for certain LWP. If that lWP exit, start my job.
2.  milestone 3    
     *  When we call syscall in LWP, the operation behaviors must work like in pthread case.        
     *  Scheduler should treat LWP in different policy which is different from normal process.               
     

Write a rough design for Milestone 2 and milestone 3.       

1.  milestone 2

     *  Process have info about their LWP.           
     *  LWP have info about the process which are belonging.         
     *  When LWP create, LWP share memory with the process which are belonging, and have independent stack and cpu state.
     *  When LWP exit, we should  save return value of LWP.
     *  When LWP join, find LWP whoose id is same as we are searching for. If id match, we should check about it's state. In case of Runnable and sleeping, we wait. Except for the previous case, we treat LWP terminated(include making unique LWP stack free) and start my job.(To connect exit and join, additional process state is required to get LWP return value.) 
          *  First, i think additional process state is needed , but after more searching, i found that the state already exit, zombie state. Zombie state is a terminated state but, still need for parent state to read child process's exit status, which include return value of child process.                    
     
2.  milestone 3    
     *  When we call syscall in LWP, the operation behaviors must work like in pthread case.
          *  Basic Operations :        
          *  Exit : All LWPS are  terminated. Before that ,We should free all LWP stacks.
          *  Fork : Child LWP also should share the same memory of the process. It's pid is Parenet LWP.
          *  Exec : All LWPS are terminated(Like Exit syscall).Terminate the process. And then, new normal process are executed.
          *  Sbrk : In multiple LWPs situation, extend the memory area of the process. And then, allocate more memory space for LWP which request more space.
          *  Kill : It's like local scope version of Exit syscall. All LWPS in the same LWP group are terminated.
     *  Scheduler should treat LWP in different policy which is different from normal process.
     *  Threat LWP Group as one process.
     *  In LWP Group, threads are selected in scheduler in their own policy.  