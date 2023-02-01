Project_01 MLFQ and Stride Scheduling
====================

#  1. Project Milestones
---------------------

Through this project we will reach two milestones.


1.  TheFirstMilestone
> Design a new scheduler with MLFQ and Stride on an abstraction level. Follow the steps below.

>a) First step: MLFQ
>*  3-level feedback queue
>*  Each level ofqueue adopts a Round Robin policy with different time quantum
>*  Each queue has a different time allotment 
>*  To prevent starvation, priority boost is required

>b) Second step:
>Combine the stride scheduling algorithm with MLFQ   
>*  Make a system call (i.e. set_cpu_share) that requests a portion of CPU 
and guarantees the calling process to be allocated that much of a CPU time.
>*  The total amount of stride processes are able to get at most 80% of the CPU time. 
    Exception handling is required for exceeding requests.
>*  The rest of the CPU time (20%) should run for the MLFQ scheduling which is the default 
    scheduling policy in this project



2.  The Second Milestone

>Implement the newly designed scheduler. Observe its behaviour and make a report.


#  2. My implementaion
----------------------
A. First step     
(Implement MLFQ scheduling) 
-----------------------------

Informations about MLFQ are needed in proc structure (struct proc in proc.h).    
`enum MLFQ_level MLFQ_lv` respresent MLFQ level.   
`enum MLFQ_level {LOW=0,MID=1,HIGH=2};`   
`int tick` is cpu time that process used in current MLFQ_level.     
  

Implement MLFQ scheduling (fun scheduler in proc.c)        
```
void
scheduler(void)
{
  struct proc *p;
  struct cpu *c = mycpu();
  c->proc = 0;
  for(;;){
    // Enable interrupts on this processor.
    sti();
	
    // Loop over process table looking for process to run.
    acquire(&ptable.lock);
    
 
    p = find_runnable_MLFQ();  
    // Find the process which is runnable by MLFQ Policy
    //  

    // Switch to chosen process.  It is the process's job
    // to release ptable.lock and then reacquire it
    // before jumping back to us.
    c->proc = p;
    switchuvm(p);
    p->state = RUNNING;
    swtch(&(c->scheduler), p->context);	
    switchkvm();

    adjust_MLFQ_state(p);
    // Adjust MLFQ state incluing incresing tick, changing lv of MLFQ
    init_MLFQ_state();
    // priority boosting
      

    // Process is done running for now.
    // It should have changed its p->state before coming back.
    c->proc = 0;

    release(&ptable.lock);
  }
}



```
    
Before switching to the process, check wheather the process is runnable or not by MLFQ policy. We will check it by using fun find_runnable_MLFQ()    
```   
// Find the process which is runnable by MLFQ Policy
struct proc*
find_runnable_MLFQ(){
  enum MLFQ_level lv= LOW;
  int tick = 1000;
  struct proc* p;
  struct proc* rp;
  rp = ptable.proc;
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
	if(p->state == RUNNABLE){
	      //The scheduler chooses the next process that’s ready from the MLFQ. 
	      //If any process is found in the higher priority queue, 
	      //a process in the lower queue cannot be selected 
	      //until the upper level queue becomes empty.
          if(p->MLFQ_lv > lv){
	    rp = p;
            lv = p->MLFQ_lv;
	    tick = p->tick;	
          }
		  else if(p->MLFQ_lv == lv){
		  ///Each level adopts the Round Robin policy 
		  ///with a different time quantum.
			if(lv == HIGH){
				if(p->tick >= tick)
				  continue;
			}
			else if(lv == MID){
				if((p->tick)/2 >= (tick/2))
				  continue;
			}
			else if(lv == LOW){
				if((p->tick)/4 >= (tick/4))
				  continue;
			}
			rp = p;
			tick = p->tick;
		  }
	}     
  }
 
  return rp;
}


```      
After process is done running, we should increment tick. We will check it by using fun adjust_MLFQ_state(proc *p)       
```
struct {
  int total_ticks_MLFQ;
} num_MLFQ;


// Adjust MLFQ state incluing incresing tick, changing lv of MLFQ
void
adjust_MLFQ_state(struct proc *p){
  p->tick++;
  num_MLFQ.total_ticks_MLFQ++;
  //Each queue has a different time allotment.
  if(p->MLFQ_lv == HIGH && p->tick >= 5){
    p->MLFQ_lv = MID;
    p->tick = 0;
  }
  else if(p->MLFQ_lv == MID && p->tick >= 10){
    p->MLFQ_lv = LOW;
    p->tick = 0;
  }
}

```         
And, if total_ticks is 100, initialize the MLFQ_state of all processes. 
(by using fun init_MLFQ_state(int total_ticks_MLFQ))    
```
// priority boosting
void
init_MLFQ_state(){
  //To prevent starvation, priority boosting needs to be performed periodically
  if(num_MLFQ.total_ticks_MLFQ >= 100){
    struct proc *p;
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
	  if(p->state == RUNNABLE){
		p->tick = 0;    
                p->MLFQ_lv = HIGH;	
	  }		
	}
    num_MLFQ.total_ticks_MLFQ = 0;

  }
}

```         
When first process is created, we should init info about MLFQ (fun userinit in proc.c).     
```
void
userinit(void)
{
  struct proc *p;
  extern char _binary_initcode_start[], _binary_initcode_size[];

  // initalize MLFQ state (total ticks)
  num_MLFQ.total_ticks_MLFQ = 0;
  ...
```         
When new process is created, we should init info about MLFQ (fun allocate in proc.c).      
```
static struct proc*
allocproc(void)
{
 ...
found:
  p->state = EMBRYO;
  p->pid = nextpid++;
  /// init MLFQ state
  p->tick = 0;
  p->MLFQ_lv = HIGH;
  num_MLFQ.HIGH++;
  ///
  ...
}
```     

Regardless of system call yield,  we should increment tick for the process to prevent gaming the scheduler(fun scheduler in proc.c).   
```
void
scheduler(void)
{
    ...
    swtch(&(c->scheduler), p->context);	
    switchkvm();


    adjust_MLFQ_state(p);
    // Adjust MLFQ state incluing incresing tick, changing lv of MLFQ
    init_MLFQ_state();
    ...



```     
By implementing fun adjust_MLFQ_state after `swtch(&(c->scheduler), p->context);` , we can increment tick for the process yield.       

change datatype of yield fun (void to int)
```
int
yield(void)
{
  ...
}
```
implement getlev      
getlev is a syscall that gives you the lv of the current process in MLFQ     
```
int 
getlev(void)
{
  enum MLFQ_level lv = myproc() -> MLFQ_lv;
  if(lv == LOW){
	return 0;
  }
  else if(lv == MID){
	return 1;
  }
  else if(lv == HIGH){
	return 2;
  }
  else{
	return -1;
  }
} 
```


B. Second step     
(Combine the stride scheduling algorithm with MLFQ) 
-----------------------------
Informations for combining Stride are needed in proc structure (struct proc in proc.h).    
`enum Proc_mode proc_mode` represent   wheather process schedulermode is MLFQ or Stride    
`enum Proc_mode { MLFQ = 0, Stride = 1};`        
`int CPU_SHARE`	represent represent CPU share for stride scheduling              
`double PASS` represent	cpu time the proc use in stride mode        

Information for combing Stride are needed (in proc.c)         
```
struct num_Stride{
  int CPU_share_Stride; // Sum of cpu_share of each stride_mode process
  double PASS_MLFQ;        // used cpu_time for MLFQ scheduling
  double PASS_Stride;      // used cpu_time for Stride scheduling
} num_Stride;

int max_stride_proc_pass = 0; //maximum pass in all stride processes
```


Combine the stride scheduling algorithm with MLFQ (fun scheduler in proc.c)       
In section 6, there is a diagram to help you understand about my logic about combined scheduler.       
```
void
scheduler(void)
{
  struct proc *p;
  struct cpu *c = mycpu();
  c->proc = 0;

  enum Proc_mode schedule_mode = MLFQ;
 
  for(;;){
    // Enable interrupts on this processor.
    sti();
	
    // Loop over process table looking for process to run.
    acquire(&ptable.lock);
	
    schedule_mode = sche_mode();
	
    if(schedule_mode == MLFQ){    
      p = find_runnable_MLFQ();  
      // Find the process which is runnable by MLFQ Policy
    }
    else if(schedule_mode == Stride){
      p = find_runnable_Stride();
    } 
    else {
      p = find_runnable_MLFQ();
    } 



    // Switch to chosen process.  It is the process's job
    // to release ptable.lock and then reacquire it
    // before jumping back to us.
    c->proc = p;
    switchuvm(p);
    p->state = RUNNING;
    swtch(&(c->scheduler), p->context);	
    switchkvm();


    if(schedule_mode == MLFQ){
      adjust_MLFQ_state(p);
      // Adjust MLFQ state incluing incresing tick, changing lv of MLFQ
      init_MLFQ_state();
      // priority boosting
	}
    else if(schedule_mode == Stride){
      adjust_Stride_state(p);
      //Adjust process pass
    }

    revaluate_PASS(schedule_mode,p);
    //revaluate Pass(cpu_time) schedule_mode use

    // Process is done running for now.
    // It should have changed its p->state before coming back.
    c->proc = 0;
    release(&ptable.lock);
  }
}
```       
First, we choose schedule_mode by fun sche_mode().       
Depend on schedule_mode , choose runnable process by schedule_mode policy.      
After switching, adjust process_info.     
And then, revaluate cpu time schedule_mode use.       


fun sche_mode is to check what schedule mode is
```
enum Proc_mode
sche_mode(void){
  if((num_Stride.CPU_share_Stride == 0)||(num_Stride.PASS_MLFQ <= num_Stride.PASS_Stride))
	return MLFQ;
  else
	return Stride;
}
```

fun find_runnable_Stride is to find the process which is runnable by Stride Policy
```
struct proc*
find_runnable_Stride(void){
  struct proc* p;
  int min_PASS = 2147483645; // choose the default min_Pass value to be large enough.
  struct proc* rp;
  rp = &ptable.proc[0];
  // choose the process with the least pass
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->state == RUNNABLE && p->proc_mode == Stride){
	  if(p->PASS < min_PASS){
		rp = p;
		min_PASS = p-> PASS;	  
	  }
    }
  }
  return rp;
}
```
fun adjust_Stride_state is to adjust the current process pass and max_stride_proc_pass
```
void
adjust_Stride_state(struct proc* p){
  p->PASS += (10000/(p->CPU_SHARE));//regard 10000 as total tickets number.	
  // adjust current process pass	
  p->PASS += (10000/(p->CPU_SHARE));  
  // adjust max_stride_proc_pass
  if(p->PASS > max_stride_proc_pass){
    max_stride_proc_pass = p-> PASS;
  }
```
fun revaluate_PASS is to revaluate Cpu_time schedule_mode use
```
void
revaluate_PASS(enum Proc_mode schedule_mode,struct proc* p){
  int CPU_S = num_Stride.CPU_share_Stride;
  // if cpu share for stride is 0, and scheduling sys keep running,
  // then cpu_share_gap between  real-time and intended keep increasing.
  // to prevent it, we should init pass_MLFQ and pass_Stride
  // when cpu_share for stride is 0 
  if(CPU_S == 0){
    num_Stride.PASS_MLFQ = 0;
    num_Stride.PASS_Stride = 0;
    // max_stride_proc_pass should be 0 when CPU_S = 0
    max_stride_proc_pass = 0;
  }
  // revaluate cpu_time schedule_mode used
  else if(schedule_mode == MLFQ){
    num_Stride.PASS_MLFQ += (10000/(100-CPU_S));
  }
  else if(schedule_mode == Stride){
    num_Stride.PASS_Stride += (10000/CPU_S);
  }
}
```

When first process is created, we should init info for combined scheduler (fun userinit in proc.c).     
```
void
userinit(void)
{
  ...
  
  // initalize MLFQ state (total ticks)
  num_MLFQ.total_ticks_MLFQ = 0;
  
  // initalize Stride state
  num_Stride.CPU_share_Stride = 0;
  num_Stride.PASS_MLFQ = 0;
  num_Stride.PASS_Stride = 0;

  p = allocproc();
  
  ...
}
```
When new process is created, we should init info for combined scheduler (fun allocproc in proc.c)
```
static struct proc*
allocproc(void)
{
  ...
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++)
    if(p->state == UNUSED)
      goto found;
  release(&ptable.lock);
  return 0;
found:
  p->state = EMBRYO;
  p->pid = nextpid++;

  /// init MLFQ state
  p->tick = 0;
  p->MLFQ_lv = HIGH;

  /// init Stride state
  p-> proc_mode = MLFQ;
  p-> CPU_SHARE = 0;
  p-> PASS = 0;

  ...
```
When exit Stride_mode process, we should revaluate cpu_share for stride_schedule_mode.(fun exit in proc.c) 
```
void
exit(void)
{
  struct proc *curproc = myproc();
  struct proc *p;
  int fd;
  if(curproc == initproc)
    panic("init exiting");

  // revaluate CPU_share_Stride
  if(curproc -> proc_mode == Stride)
    num_Stride.CPU_share_Stride = num_Stride.CPU_share_Stride - (curproc -> CPU_SHARE);
  ...
}
```
If we want to change MLFQ process to Stride or change Stride process's cpu share,          
we can use system call "set_cpu_share"

```
int
set_cpu_share(int i){
  // logic of checking wheather requested cpu_share is possible 
  // is slightly different depending on the mode of process
  if (i <= 0)
    // Error, CPU share for Stride cannnot lower than positive int
	return -1;
  
  // current proccess mode is not Stride mode
  if(myproc()->proc_mode != Stride){
    if(num_Stride.CPU_share_Stride + i > 80){
      //Error, CPU share for Stride cannot exceed 80%.	
      return -1;
    }
    else{
      // Set INFO about Stride scheduling for the process
	  myproc()->CPU_SHARE = i;
	  num_Stride.CPU_share_Stride =  num_Stride.CPU_share_Stride + i;
	  // changing mode with Stride
	  myproc()->proc_mode = Stride;
	  // if new stride_proc pass is 0 and if stride scheduling has continued
	  // then cpu_share_gap between  real-time and intended
	  // As long as the stride scheduling continues, cpu_share will be larger than intended
	  // to prevent that situation, we should init new proc pass to "max_stride_proc_pass" not 0
	  myproc()->PASS = max_stride_proc_pass;
	  
	  return 0;
	}
  }
  // current proccess mode is alreadly Stride mode
  else{
    if((num_Stride.CPU_share_Stride + i - (myproc()->CPU_SHARE)) > 80){
      //Error, CPU share for Stride cannot exceed 80%.
      return -1;
    }
    else{
      // Change INFO about Stride scheduling for the process
      myproc()->CPU_SHARE = i;
      num_Stride.CPU_share_Stride =  num_Stride.CPU_share_Stride + i - (myproc()->CPU_SHARE);
      // similar reason to above part (init new proc pass to "max_stride_proc_pass")
      myproc()->PASS = max_stride_proc_pass;
      return 0;
    }
  }
}
```

# 3. Implementation specification
---------------------
1. The original xv6 scheduler

>  xv6 uses RR (Round Robin) scheduling as a default scheduling algorithm.     
When a timer interrupt occurs, the currently running process is switched over to the next runnable process.     
The time interval between consecutive timer interrupts is called a tick.     
The default value set for the tick in xv6 is about 10ms.

2. MLFQ (Multilevel feedback queue) scheduling
>*  MLFQ consists of three queues with each queue applying the round robin scheduling.      
=> by add info(`enum MLFQ_level MLFQ_lv;`) in proc structure in proc.h.      
   
>*  The scheduler chooses the next process that’s ready from the MLFQ.    
If any process is found in the higher priority queue, a process in the lower queue cannot be selected until the upper level queue becomes empty.          
=> we choose mlfq process by above policy.         
find_runnable_MLFQ() in proc.c include this Policy.   
 
>*  Each level adopts the Round Robin policy with a different time quantum.    
– The highest priority queue: 1 tick    
– Middle priority queue: 2 ticks    
– The lowest priority queue: 4 ticks          
=>
when we choose mlfq process in find_runnable_MLFQ(), we treat tick in form of tick/(time quantum) in fun find_runnable_MLFQ().       
For example, if mid_lev mlfq process(proc_a) whose tick is 2 is chosen by fun find_runnable_MLFQ(), (if boosting doesn't work,),then after proc_a is switch back, and when fun find_runnable_MLFQ() try to find runnable process, proc_a will be choosen becasue we treat tick in form of tick/(time quantum) (int(2/2) == int(3/2)). In this way ,we can follow time quantum policy.          

>*  Each queue has a different time allotment.    
– The highest priority queue: 5 ticks    
– Middle priority queue: 10 ticks         
=>
The above policy is reflected in fun adjust_MLFQ_state(in proc.c).

>*  To prevent starvation, priority boosting needs to be performed periodically.    
– Priority boosting is the only way to move the process upward.    
– Frequency of priority boosting: 100 ticks of MLFQ scheduling     
=> by fun init_MLFQ_state(in proc.c), we boost priority.      

>*  MLFQ should always occupy at least 20% of the CPU share.        
=> by fun set_cpu_share(in proc.c), mlfq schedule mode will occupy at least 20% of cpu share.

3.  Stride scheduling
>*  If a process wants to get a certain amount of CPU share, then it should invoke a new system call to request the desired amount of CPU share.      
=> syscall set_cpu_share(in proc.c) do that jobs.     
>*  When a process is newly created, it initially enters the MLFQ.   
The process will be managed by the stride scheduler only if the set_cpu_share() system call has been invoked.    
=> in fun allocproc, when new process is created, default schedule mode is mlfq.         
=>  when syscall set_cpu_share(in proc.c) works successfully, the process schedule mode is changed to Stride.    

                 
>Below two policy is reflected in system call fun set_cpu_share(in proc.c).
>*  The total sum of CPU share requested from the processes in the stridequeue can not exceed 80% of the total CPU time.    
Exception handling needs to be properly implemented to handle oversubscribed requests.
>*  Do not allocate CPU share if the request induces surpass ofthe CPU share limit.

4.   Required system calls 
>*  yield: yield the cpu to the next process   
– int sys_yield(void) - wrapper   
– int yield(void) - system call    
– Return 0.    
– Gaming the scheduler: Calling the system call yield before a tick is done will allow a process to stay in the high level of a MLFQ for as long as the programmer wants.   
In this project, we will forbid this by incrementing a tick for the process in such cases.          
=> Regardless of whether the process yields or not, we increment the tick.     

>*  getlev: get the level of the current process in theMLFQ.    
– int sys_getlev(void) - wrapper    
– int getlev(void) - system call    
– Return one of the levels of MLFQ (0/1/2), otherwise a negative number.      
=> 2 is highest lev(highest priority), 1 is mid_lev, and 0 is lowest lev(lowest priority).        
****(NOTICE)The settings for mlfq lv are not what the instructor intended.

>*  set_cpu_share: inquires to obtain a cpu share (%).    
– int sys_set_cpu_share(void) - wrapper    
– int set_cpu_share(int) - system call    
– Return 0 if successful, otherwise a negative number.


# 4. Analysis report
---------------------

1.  MLFQ scheduler

In theoretically ideal case,if only single mlfq process was still running, the ratio of processes at each level would be 85:10:5. (0_lv:1_lv:2_lv)       
(The mlfq state is initialized every time total_tick is 100, so the first 5 ticks are at 2_lv, the next 10 ticks are at 1_lv, and the rest of the ticks are at 0_lv.)     
If two mlfq process was still running, the ratio of processes at each level would be 70:20:10. (0_lv:1_lv:2_lv)      
If three mlfq process was still running, the ratio of processes at each level would be 55:30:15. (0_lv:1_lv:2_lv)     
```
/// when single mlfq process is running.
$ test_scheduler
MLfQ(compute), cnt : 286380, lev[0] : 239876, lev[1] : 31375, lev[2] : 15129
// 83.x:10.x:5.x
$ test_scheduler
MLfQ(compute), cnt : 273473, lev[0] : 228804, lev[1] : 30273, lev[2] : 14396
// 83.x:11.x:5.x
$ test_scheduler
MLfQ(compute), cnt : 261825, lev[0] : 220197, lev[1] : 27914, lev[2] : 13714
//84.x:10.x:5.x

/// when two mlfq processes are running.
$ test_scheduler
MLfQ(compute), cnt : 99901, lev[0] : 64123, lev[1] : 23845, lev[2] : 11933
MLfQ(compute), cnt : 105470, lev[0] : 69446, lev[1] : 23969, lev[2] : 12055
// 65.x:23.x:11.x
$ test_scheduler
MLfQ(compute), cnt : 130462, lev[0] : 88857, lev[1] : 27776, lev[2] : 13829
MLfQ(compute), cnt : 126352, lev[0] : 84986, lev[1] : 27136, lev[2] : 14230
// 67.x:21.x:10.x
$ test_scheduler
MLfQ(compute), cnt : 124678, lev[0] : 83226, lev[1] : 27628, lev[2] : 13824
MLfQ(compute), cnt : 120397, lev[0] : 79178, lev[1] : 27523, lev[2] : 13696
// 66.x:22.x:11.x

/// when three mlfq processes are running.
$ test_scheduler
MLfQ(compute), cnt : 94001, lev[0] : 52498, lev[1] : 27319, lev[2] : 14184
MLfQ(compute), cnt : 91668, lev[0] : 50026, lev[1] : 26966, lev[2] : 14676
MLfQ(compute), cnt : 84782, lev[0] : 43187, lev[1] : 27085, lev[2] : 14510
// 53.x:30.x:16.x
$ test_scheduler
MLfQ(compute), cnt : 89112, lev[0] : 50005, lev[1] : 25527, lev[2] : 13580
MLfQ(compute), cnt : 85519, lev[0] : 46641, lev[1] : 25550, lev[2] : 13328
MLfQ(compute), cnt : 78310, lev[0] : 38598, lev[1] : 26316, lev[2] : 13396
// 53.x:30.x:15.x
$ test_scheduler
MLfQ(compute), cnt : 95961, lev[0] : 50791, lev[1] : 30463, lev[2] : 14707
MLfQ(compute), cnt : 94504, lev[0] : 49112, lev[1] : 30782, lev[2] : 14610
MLfQ(compute), cnt : 86913, lev[0] : 41640, lev[1] : 30148, lev[2] : 15125
// 51.x:32.x:16.x
```
The mlfq scheduler seems to be working fine while preserving the MLFQ policy set. 
         
          
      
2.  Combine the stride scheduling algorithm with MLFQ      

In the theoretical ideal case, if 2 mlfq processes and 1 stride process are running, then stride cpu_time/total cpu time will be the CPU share of the stride process.
```
$ test_scheduler
STRIDE(5%), cnt : 25863
MLfQ(compute), cnt : 244910
MLfQ(compute), cnt : 239494
// stride cpu_time = 5.x %
$ test_scheduler
MLfQ(compute), cnt : 216205
STRIDE(10%), cnt : 47980
MLfQ(compute), cnt : 210673
// stride cpu_time = 10.x %
$ test_scheduler
STRIDE(20%), cnt : 75242
MLfQ(compute), cnt : 150629
MLfQ(compute), cnt : 147903
// stride cpu_time = 20.x %
$ test_scheduler
STRIDE(40%), cnt : 134287
MLfQ(compute), cnt : 102085
MLfQ(compute), cnt : 102106
// stride cpu_time = 39.x %
$ test_scheduler
STRIDE(60%), cnt : 207920
MLfQ(compute), cnt : 75115
MLfQ(compute), cnt : 75780
// stride cpu_time = 57.x %
$ test_scheduler
STRIDE(80%), cnt : 306509
MLfQ(compute), cnt : 41130
MLfQ(compute), cnt : 39712
// stride cpu_time = 79.x %
```
If 2 mlfq processes and 2 stride processes are running (cpu time for each stride process)/total cpu time will be CPU share of each stride process.
```
$ test_scheduler
STRIDE(5%), cnt : 15054       //process a
MLfQ(compute), cnt :  116721
STRIDE(15%), cnt : 42777      //process b
MLfQ(compute), cnt : 112990
// cpu_time of process a = 5.x %
// cpu_time of process b = 14.x %
$ test_scheduler
MLfQ(compute), cnt : 146130
STRIDE(35%), cnt : 164891     //process a
MLfQ(compute), cnt : 145416
STRIDE(5%), cnt : 24964       //process b
// cpu_time of process a = 34.x %
// cpu_time of process b = 5.x %
$ test_scheduler
STRIDE(55%), cnt : 257700     //process a
MLfQ(compute), cnt : 97198
MLfQ(compute), cnt : 94944
STRIDE(5%), cnt : 24706       //process b
// cpu_time of process a = 54.x %
// cpu_time of process b = 5.x %
$ test_scheduler
STRIDE(75%), cnt : 361249     //process a
MLfQ(compute), cnt : 49140
MLfQ(compute), cnt : 47919
STRIDE(5%), cnt : 24578       //process b
// cpu_time of process a = 74.x %
// cpu_time of process b = 5.x %
$ test_scheduler
STRIDE(15%), cnt : 55109      //process a
STRIDE(35%), cnt : 125503     //process b
MLfQ(compute), cnt : 90499
MLfQ(compute), cnt : 93560
// cpu_time of process a = 15.x %
// cpu_time of process b = 34.x %
$ test_scheduler
STRIDE(55%), cnt : 254406     //process a
MLfQ(compute), cnt : 71749
STRIDE(15%), cnt : 70917      //process b
 MLfQ(compute), cnt : 72118
// cpu_time of process a = 54.x %
// cpu_time of process b = 15.x %
$ test_scheduler
STRIDE(35%), cnt : 160978     //process a
STRIDE(45%), cnt : 207837     //process b
MLfQ(compute), cnt : 50399
MLfQ(compute), cnt : 71472
// cpu_time of process a = 32.x %
// cpu_time of process b = 42.x %
```
The combined scheduler seems to work fine while preserving the policy set.        

# 5. Part of the project I was struggling with
---------------------
1. Threat MLFQ scheduling and stride scheduling are the two large processes of stride scheduling.             
When designing combined scheduler in the first time, immediately the above idea came to mind. But, in implementing process, i found the difference between real cpu_share and intended cpu_share. When testing 2 stride process is running, stride process's are intended to have 15% and 5% cpu share but actual cpu share was about 6% and 2%. I tried to figure out what's going on, but I failed and almost gave up.          
When running a test code in simple situation in despair, i found out that when 1stride and 2 mlfq process are running, scheduler work fine! At that time, i realized there is wrong logic in revalutate scheduler_mode Pass.      
In the first implementation, when the stride process switches back to the scheduler, it re-evaluates the Pass to stride_schedule_mode as follows: `num_Stride.PASS_Stride += (10000/(p->CPU_SHARE));`     
It was huge mistake because we regard MLFQ scheduling and stride scheduling as two big processes. So the stride_scheduling_mode's stride should be proportional to total cpu share for stride process , not cpu share for individual process. I fixed that part as follows : `num_Stride.PASS_Stride += (10000/CPU_S);`
Through this incident, I once again realized that writing test code meticulously is the important for debugging.

2. when cpu_share for stride is 0 , when process is changed to Stride mode.          
My first logic to choose process to switch is just comparing stride_mode_pass and mlfq_mode_pass.
In that case, xv6 did not work normally. So, i change my logic as follows: When cpu_share for stride is 0, scheduler should run in mlfq mode, and mlfq_pass should be 0.              
"mlfq_pass should be 0" is because if cpu share for stride is 0, and scheduling sys keep running, then cpu_share_gap between  real-time and intended keep increasing. To prevent it, we should init pass_MLFQ and pass_Stride.           
After changing logic, i found is no consistency between "when cpu_share for stride is 0" and "When process is changed to Stride mode". When process is changed to Stride mode, cpu_share_gap exist similarly. So, i add code as follows when process is changed to Stride mode in set_cpu_share function : `myproc()->PASS = max_stride_proc_pass;` max_stride_proc_pass means maximum pass in all stride processes.      


# 6. Resources to help you understand
---------------------
Abstract logic diagram inside the for loop of the function scheduler.                        
![image](https://user-images.githubusercontent.com/96645965/216070813-3164fa0c-09b2-4620-8d1f-ef75f2890728.png)



