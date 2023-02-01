Project_02_Light weight Process
====================
I fail to implement interaction with the schedulers(project1).      


#  1. Design plan for the project
---------------------

Through this project we will implement following goals.

1.  The First goal : Implement Basic LWP Operations - Create, Join and Exit.             
> Design Basic LWP Operations and interaction with other services in xv6.   
                   
> First step: Design Basic LWP Operations
>*  `int thread_create(thread_t * thread, void * (*start_routine)(void *), void *arg);`
> Threre are three things to make new thread.
> 1. New thread share memory space with it's parent.
> 2. New thread has it's own independent cpu state.
> 3. New thread has it's own user stack.
>> To implement thread_create, there are following three questions to solve.
>>> Q1. How does thread share memory space with it's parent?            
>>> Q2. How does thread work according to it's start routine?            
>>> Q3. Where will the independent user stack be placed in the shared memory space?
>>>                               
>> These are my answer to those questions.                
>>> A1. By using same pgdir, new thread can use same memory space with it's parent.            
>>> A2. Just set eip(new thread's trapframe's) to start_routine address.   
>>> A3. When a thread is created, user stack should be placed in prefixed area for process.
        This make easy to handle thread's userstack location when executing thread_create and thread_join.
>*  `void thread_exit(void *retval);`            
> These are the sequence of executing exit.                
> 1. Wakeup thread's parent.
> 2. Before exit, we have to handle child of the thread.
> 3. Change state of thread to ZOMBIE, and save return value of the thread.
>*  `int thread_join(thread_t thread, void **retval);`                  
> These are the sequence of executing join                
> 1. parent process should wait until choosen child thread state is ZOMBIE.
> 2. During waiting, parent process sleep until it's child wake up parent process.
> 3. If choosen child thread state is ZOMBIE, we should init it's info.
> 4. We don't have to deallocate child's user stack becasue we will use it again.
> 5. We use 'allocproc func' to make new thread. 'allocproc func' includes allocating kernel stack. So, we have to free kstack. Otherwise, memory space we cannnot use will increases while repeatly executing thread_create and thread_terminating.
      
2. The Second goal : Implement Interaction with other services in xv6             
> Design interaction with other services in xv6.
>*  Interaction with system calls in xv6
>*  Interaction with the schedulers that you implemented in Project 1: MLFQ and Stride.

#  2. My implementaion
----------------------
A. First step     
(Implement Basic LWPOperations - Create, Join and Exit.) 
-----------------------------
Informations about thread are needed in proc structure (struct proc in proc.h).
*  `int is thread`   if the process is lwp, then 1 else 0.
*  `void *ret_val`   address of return value of the thread.
*  `int hasthread`   if the process has lwp, then 1 else 0. It is only used to init sz_thread and ex_thread.
*  `int isthread`   if the process is lwp, then 1 else 0.
*  `uint sz_thread[NTHREAD]` info about prefixed userstack location
*  `uint ex_thread[NTHREAD]` info about prefixed userstack is used now or not.
*  `int thread_num;` index about the prefixed userstack location which lwp are using.            
            
            
Implement thread creating (fun thread_create in proc.c)           
This function can be used in parent process.
> These are the sequence of executing create  
> 1. Init sz_thread[i] and ex_thread[i] of parent process.
> 2. Allocate process for thread by using function allocproc. (allocproc includes allocating kernel stack.)
> 3. Thread share memoryspace(pgdir) with parent.
> 4. We have prefixed userstack location. If there is preallocated userstack in that location, use it. Otherwise, we have to allocate userstack(Size is PGSIZE * 2).
> 5. Share trapframe address with parent. (Parent and child has different kernel stack!!)
> 6. Push arguement info to user stack. Insert info about user stack address and start_routine address.
> 7. Init extra thread info.      
>`##1 part is come from fork function. I don't fully understand this part right now.`
> 8. Change thread state to RUNNABLE (this part is protected by lock mechanism)

```
//implement Basic LWP Operation - Create,Join, and Exit
//thread_create is syscall
//method to create threads within the process.
//From that point on, the execution routine assigned to each thread starts.
int
thread_create(thread_t * thread,void * (*start_routine)(void *),void *arg)
{ //cprintf("%dcreate\n",&thread);
  uint sz,sp,i,ustack[4];
  pde_t *pgdir;
  struct proc *np;
  struct proc *curproc = myproc();
  if(curproc->hasthread == 0){
	for(i = 0;i < NTHREAD ;i++){
	  curproc->sz_thread[i] = 0;
	  curproc->ex_thread[i] = 0;
    } 
    curproc->hasthread =1;
  }
  // Allocate process for thread.
  if((np= allocproc()) == 0)
    goto bad;
  // Share memoryspace(pgdir) with parent
  np->pgdir = curproc->pgdir;
  pgdir = curproc -> pgdir;
  *np->tf = *curproc->tf;
  // Allocate two pages at the next page boundary.
  // Make  the user stack.
  for(i = 0;i < NTHREAD ;i++){
	if(curproc->ex_thread[i] == 0){
		if(curproc->sz_thread[i] == 0){
		  if(i==0){
			sz = curproc-> sz;
                  }
		  else{
			sz = curproc->sz_thread[i-1];
			sz += PGSIZE;
		  } 
		  acquire(&ptable.lock);
		  if((sz = allocuvm(pgdir, sz, sz + 3*PGSIZE)) == 0)
			goto bad;
		  release(&ptable.lock);	
		  sz = sz - PGSIZE;
		  curproc->sz_thread[i] = sz;
		}
      np->sz =  curproc->sz_thread[i];
      curproc->ex_thread[i] = 1;
      np-> thread_num = i;
      break;
    }
  }
  //*np->tf = *curproc->tf;
  sp = np->sz;  
  
  // Push argument.
  ustack[3]=(uint)arg; 
  ustack[2]=0;
  ustack[1]=(uint)ustack[3];
  ustack[0]=0xffffffff;
	
  sp-=16;
  if(copyout(np->pgdir,sp,ustack,16)<0)
    goto bad;
  // insert info about it's userstackpointer and start_routine to thread
  np->tf->esp = sp;
  np->tf->eip = (uint)start_routine;
  np->tf->eax=0;
  // init thread id  
  *thread = np->pid;
  // init thread state
  np -> isthread = 1;
  np -> ret_val = 0;
  np->parent=curproc;
  if(curproc->hasthread == 1){
	np->mother = curproc;	
    //cprintf("//\n");
  }
  else{
	np->mother = curproc->mother;
  }
  //copy parent's file descriptor
  for(i = 0; i < NOFILE; i++) 
    if(curproc->ofile[i])
      np->ofile[i] = filedup(curproc->ofile[i]);
  np->cwd = idup(curproc->cwd);
  
  safestrcpy(np->name, curproc->name,sizeof(curproc->name));
  acquire(&ptable.lock);
  np->state = RUNNABLE;
  release(&ptable.lock);
  //cprintf("[Create] DONE! pid : %d parent ; %d\n",np->pid,np->parent->pid);
  return 0;
 bad:
  return -1;
}
```
Implement thread exiting (fun thread_exit in proc.c)         
This function can be used in thread(child of parent process).      
```
//thread_exit is syscall
//method to terminate the thread in it.
//we call thread_exit fun at the end of a thread routine.
void
thread_exit(void *retval){
  //cprintf("entry exit");
  struct proc *curproc = myproc();
  struct proc *p;
  if(curproc == initproc)
    panic("init exiting");
  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;
  acquire(&ptable.lock);
  
  // Pass abandoned children to init.
  //# We have to modify this part when we consider interaction with syscall.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->parent == curproc){
	  p->parent = initproc;
	  if(p->state == ZOMBIE)
		wakeup1(initproc);
    }
  }
  //#
  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  curproc->ret_val = retval;
  // Parent might be sleeping in wait().
  wakeup1(curproc->parent);
  sched();
  panic("zombie exit");
} 

```
Implement thread joining (fun thread_exit in proc.c)         
This function can be used in parent process.
```
//thread_join is syscall
//method to wait for the thread specified by the argument to terminate.
//If that thread has already terminated, then this returns immediately.
//In this process, we have to clean up the resources including page_table,
//allocated memories and stacks.
int
thread_join(thread_t thread, void **retval){
  //cprintf("entr join\n");
  struct proc *p;
  struct proc *curproc = myproc();
  acquire(&ptable.lock);
  for(;;){
    // Scan through table looking for exited children.
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
	  //cprintf("entr join for \n");
      if(p->parent != curproc || p->pid != (int)thread)
        continue;
      if(p->state == ZOMBIE){
        // Found one.
        *retval = p->ret_val;
        kfree(p->kstack);
        p->kstack = 0;
        p->sz = curproc->sz;
	    curproc->ex_thread[p->thread_num]=0;
        p->pid = 0;
        p->parent = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;
        p->tick = 0;
        p->MLFQ_lv = HIGH;
        p->proc_mode = MLFQ;
        p->CPU_SHARE = 0;
        p->PASS = 0;
        p->ret_val = 0;
	    p->thread_num = -1;
	    p->isthread = 0;
        p->mother = initproc;
        release(&ptable.lock);
        return 0;
      }
    }
    // Wait for children to exit.  (See wakeup1 call in proc_exit.)
    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }

```

----------------------
A. Second step     
(Implement Interaction with other services in xv6) 
-----------------------------
Implement interaction with Exit syscall (fun exit in proc.c)
> If one member belonging to a lwp group exit, all member exit.
> To implement this policy, exit func should kill other members if curproc is in lwp group.
```
// Exit the current process.  Does not return.
// An exited process remains in the zombie state
// until its parent calls wait() to find out it exited.
void
exit(void)
{
  struct proc *curproc = myproc();
  struct proc *p;
  void* dum_retval;
  int fd;
  //uint sp;
  //int arg = 0;
  if(curproc == initproc)
    panic("init exiting");
  // if lwp call exit, all lwp belonging to it's mother should be terminated and mother also should be terminated.
  
  //1. mother process exit case
  //all lwp should call exit and mother process should call join.
  if(curproc->hasthread == 1){
	curproc->exiting = 1;
    // Scan through table looking for exited children.
	RE:
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
	  if(p->parent != curproc)
		continue;
      if(p->state == ZOMBIE){
	//	cprintf("%d\n",p->pid);
        thread_join(p->pid,&dum_retval);
	//	cprintf("%d join_s\n",p->pid);
      }
	  else{
		p->killed = 1;
		wakeup1(p);
	  }
    }
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->parent != curproc)
        continue; 
        
      else{
	//	  cprintf("fail\n");
          goto RE;
      }
    }
  }
  //2. child thread exit case
  // we should call exit in mother process.
  if(curproc->isthread == 1){
	if(curproc->parent->exiting != 1){
		acquire(&ptable.lock);
		curproc->parent->killed = 1;
		curproc->parent->exiting = 1;
		release(&ptable.lock);
	//	cprintf("%d exit_s\n",curproc->pid);
		
	}
  }

...

}
```
Implement interaction with Fork syscall (fun fork in proc.c)      
> If we try to fork mother process of a lwp group, we should fork child threads too.
> Forking child thread is implemented by fork_child func.
```
// Create a new process copying p as the parent.
// Sets up stack to return as if from system call.
// Caller must set state of returned proc to RUNNABLE.
int
fork(void)
{
...
    if(fork_child(np,curproc)== -1)
	  return -1;
    
  release(&ptable.lock);
  return pid;
}
```
Implement interaction with Exec syscall (fun exec in exec.c)   
> If we try to exec in a lwp group, we have to kill other members except current thread(or mother process).
> Killing remaining threads is implemented by kill_lwpgroup fun.          
```
int
exec(char *path, char **argv)
{
  char *s, *last;
  int i, off;
  uint argc, sz, sp, ustack[3+MAXARG+1];
  struct elfhdr elf;
  struct inode *ip;
  struct proghdr ph;
  pde_t *pgdir, *oldpgdir;
  struct proc *curproc = myproc();
  int islwpgroup = 0;

  if(curproc->isthread == 1){
	islwpgroup = 1;
    kill_lwpgroup(curproc->mother->pid,curproc);
  }
  ...
  
  if(islwpgroup == 0)
    freevm(oldpgdir);
  return 0;
 ...
}
```
Implement interaction with Sbrk syscall (fun sys_sbrk in sysproc.c)
> In my design, thread's stacks are located in prefixed location.
> So, implement interaction with Sbrk is limited.
> Because preallocating PGSIZE before and after the stack area(in thread_create fun), we can resize stack only -+PGSIZE.
> If users use sbrk to increase the stack size by  more than PGSIZE., os is not responsible for the problem.(my design weakness.)
```
{
  int addr;
  int n;
  
  if(argint(0, &n) < 0)
    return -1;
  addr = myproc()->sz;


  if(myproc()->isthread ==1){
	myproc()->sz = myproc()->sz + n;
	return addr;
  }


  if(growproc(n) < 0)
    return -1;
  return addr;
}
```
Implement interaction with Kill syscall (fun kill in proc.c)
> If we kill a thread, operating system will exit that thread.   
> We alreadly implement interaction with exit syscall, so kill syscall works well too. 
Implement interaction with Pipe syscall.
> Lwp group share it's memory space.        
> So, pipe syscall works well in lwp.   
Implement interaction with sleep syscall.
> I design lwp as process in the ptable ,but belonging to their mother process.  
> So, sleep syscall works well in lwp.