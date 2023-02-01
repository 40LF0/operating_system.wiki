Project_03 Semaphore and Readers-Writer lock
====================

#  1. Project Overview
---------------------

1.  What is semaphore?    
Semaphores are variables or abstract data types which are used to protect critical sections by providing mutual exclusion. The user creates a semaphore with an initial value assigned. The value of the semaphore determines the accessibility to a critical section.(If the value is 0, access is not granted, else the value represents the number of threads that can access the critical section concurrently.) <Notice!!> The semaphore value must be modified accordingly during the entrance and the exit of a critical section.
2.  What is Readers-writer lock?    
Using mutex can guarantee correctness, but may lack efficiency in certain cases. In the case of readers-writers problem, mutex may be used to protect the shared resource. But depending on the number of readers and writers, using mutex may turn out to be a poor solution in terms of performance. In the readers-writers problem, readers may perform it's job without being blocked by other readers. The readers-writer lock allows multiple readers to access a critical section concurrently as long as there are no waiting writers. A read lock is held for a reader entering the critical section, and multiple read locks may be held concurrently. A writer lock is held for a writer to enter the critical section, and write locks are to be held exclusively, blocking the execution of both readers and other writers.      


#  2.Implementation
---------------------

1. Simplified Semaphore and Readers-writer Lock     
The goal of this project is to create a much simplified version of a semaphore an a readers-writer lock in the xv6.The semaphore implementation must be able to protect the critical section. The readers-writer lock must be implemented using semaphore. Both of the implementation must be exposed to the user level, thus allowing users to use the semaphore a nd the readers-writer lock. The simplified specification of the two features are listed below.      

2. Implement the Basic Semaphore and the Readers-writer Lock.    
a) semaphore : The semaphore structure and the APIs related to semaphore.      
>1. xem_t        
>           
>We define xem_t type to service normal tools which are semaphores. xem_t variables should be initalized by xem_init function which show that given semahore should be shared within processes or process's threads. After initalize variables, we can implement synchronization by using fun xem_wait and fun xem_unlock. Fun xem_unlock increase semaphore which means unlocking shared-resources-Lock. Fun xem_wait decrease semaphore which means locking shared-resources-Lock. So, critical section should be started by fun xem_wait and ended by fun xem_unlock.                              
```
typedef struct	
{	
  uint value;	
}xem_t;
```
>                          
>2.  int xem_init(xem_t *xem);         
>                       
>fun xem_init initialize the semaphore at the address pointed to by xem. Initial value for xem's value should be 1. fun xem_init returns 0 on success
```
int 	
xem_init(xem_t *semaphore){	
  semaphore-> value = 1;	
  return 0;	
}
```
>               
>3.  int xem_wait(xem_t *xem);  
>           
>fun xem_wait decrements the semaphore pointed to by xem. If the semaphore's value is greater than zero, then the decrement proceeds, and the function return, immediately. If the semaphore currently has the value zero, process stop running. fun xem_wait returns 0 on success; -1 on error.            
> By using atomic instruction xchg, we can guarantee concurrency about semaphore's value.      
> By using fun yield, we can stop running process immediately, if semaphore's value is zero.         
```
int 

xem_wait(xem_t *semaphore){
  while(1){
	if(xchg(&semaphore->value,0)==1){  
	  return 0;	
	}
	yield();
  }
  return -1;
}
```
      
>             
>4. int xem_unlock(xem_t *xem);       
>         
>fun xem_unlock increments the semaphore pointed to by xem. If the semaphore's value is  zero, then the increment proceeds, and the function return, immediately. If the semaphore's value consequently becomes greater than zero, process stop running. fun sem_wait returns 0 on success; -1 on error.       
> By using atomic instruction xchg, we can guarantee concurrency about semaphore's value.         
> By using fun yield, we can stop running process immediately, if semaphore's value is greater than zero.       
```
int
xem_unlock(xem_t *semaphore){
	while(1){
	  if(xchg(&semaphore->value,1)==0){
		return 0;
	  }
	  yield();
	
	}
  return -1;	
}
```
>     

b) reader-writer lock : The reader-writer lock structure and related APIs.      
>1. rwlock_t       
>           
>We define rwlock_t type to service normal tools which are reader-writer locks. rwlock_t variables should be initalized by rwlock_init function which show that given reader-writer lock should be shared within processes or process's threads. After initalize variables, we can implement synchronization by using fun rwlock_acquire_readlock,fun rwlock_release_readlock, fun rwlock_acquire_writelock and fun rwlock_release_writelock.                              
```
typedef struct
{
  xem_t lock;
  xem_t writelock;
  int readers;	
}rwlock_t;
```
>                          
>2.int rwlock_init(rwlock_t *rw);         
>                       
>fun xem_init initialize the reader-writer lock at the address pointed to by rw. Initial rw's reader value is 0. We should initialize two semaphore which are rw's lock and rw's writelock. fun rwlock_init returns 0 on success.
```
int
rwlock_init(rwlock_t *rw){
  rw->readers = 0;
  xem_init(&rw->lock);
  xem_init(&rw->writelock);
  return 0;
}
```
>               
>3.  int rwlock_acquire_readlock(rwlock_t *rw);  
>           
>fun rwlock_acquire_readlock increments reader pointed to by rw. After increment, if the reader's value is one, then we lock writelock.(Which means, while readers are reading sth, writer cannnot write sth.) fun rwlock_acquire_readlock returns 0 on success.                 
```
int
rwlock_acquire_readlock(rwlock_t *rw){
  xem_wait(&rw->lock);
  rw->readers++;
  if(rw->readers == 1){
	xem_wait(&rw->writelock);
  }
  xem_unlock(&rw->lock);
  return 0;
}
```
      
>             
>4.int rwlock_release_readlock(rwlock_t *rw);       
>         
>fun rwlock_release_readlock decrements reader pointed to by rw. After decrement, if the reader's value is zer0, then we unlock writelock.(Which means, if there is no reader reader, writer can write sth.) fun rwlock_release_readlock returns 0 on success.                     
```
int
rwlock_release_readlock(rwlock_t *rw){
  xem_wait(&rw->lock);
  rw->readers--;
  if(rw->readers == 0){
    xem_unlock(&rw->writelock);
  }
  xem_unlock(&rw->lock);
  return 0;
}
```
>     
>5.int rwlock_acquire_writelock(rwlock_t *rw);       
>         
>fun rwlock_acquire_writelock lock writlock pointed to by rw. fun rwlock_release_writelock returns 0 on success.                     
```
int
rwlock_acquire_writelock(rwlock_t *rw){
  xem_wait(&rw->writelock);
  return 0;
}

```
>     
>     
>6.int rwlock_release_writelock(rwlock_t *rw);       
>         
>fun rwlock_release_writelock unlock writlock pointed to by rw. fun rwlock_release_writelock returns 0 on success.                     
```
int
rwlock_release_writelock(rwlock_t *rw){
  xem_unlock(&rw->writelock);
  return 0;
}

```
>  


#  3. Test for semaphore and reader-writer-lock.
---------------------

  
1. Test for semaphore. (in test_xem.c)
```
#include "types.h"
#include "stat.h"
#include "user.h"
#define loops 10000 
#define NUM_THREAD 10
 
int shared = 0;
xem_t xem;
void *threadFunc(void* arg){
  for(int j = 0 ; j < loops ; j ++){
	if(xem_wait(&xem) != 0){
	  printf(1,"xem_wait error\n");
	  exit();
	}
	shared++;
	if(xem_unlock(&xem) !=0){
	  printf(1,"xem_unlocl error\n");
	  exit();
	}
  }
  thread_exit(0);
  return 0;
  
}
int
main(int argc, char *argv[])
{
  thread_t t[NUM_THREAD];
  int s;
  int dum = 0;
  void *retval;
  if(xem_init(&xem) !=0){
	printf(1,"sem_init error\n");
	exit();
  }
  for(int i = 0 ; i < NUM_THREAD ; i++){
	s = thread_create(&t[i],threadFunc,(void*)dum);
	if(s != 0){
		printf(1,"thread_create error\n");
		exit();
	}
  }
  for(int i = 0 ; i < NUM_THREAD ; i++){
    s = thread_join(t[i],&retval);
    if(s != 0){ 
        printf(1,"thread_join error\n");
        exit();
    }   
  }
  printf(1,"shared = %d\n",shared);
  exit();
}  
```
The result of the test is "shared = 100000".                    
Through the above test, it can be seen that the semaphore guarantees concurrency.

2. Test for reader-writer lock. (in test_rwl.c)
```
#include "types.h"
#include "stat.h"
#include "user.h"
#define loops 1000
#define NUM_THREAD 10
 
int buffer;
rwlock_t rwl;
void *writer(void *arg){
  for(int i = 0 ; i < loops ; i ++){
	if(rwlock_acquire_writelock(&rwl) != 0){
	  printf(1,"acquire_writelock error\n");
	  exit();
	}
	buffer++;
    printf(1,"write %d\n",buffer);
	if(rwlock_release_writelock(&rwl) !=0){
	  printf(1,"release_writelock error\n");
	  exit();
	}
	yield();
  }
  thread_exit(0);
  return 0;
}
void *reader(void *arg){
  for(int i = 0 ; i < loops ; i ++){
	if(rwlock_acquire_writelock(&rwl) != 0){
	  printf(1,"acquire_readlock error\n");
	  exit();
	}
	printf(1,"read: %d\n",buffer);
	if(rwlock_release_writelock(&rwl) !=0){
	  printf(1,"release_readlock error\n");
	  exit();
	}
    yield();
  }
  thread_exit(0);
  return 0;
}
int
main(int argc, char *argv[])
{
  thread_t t[NUM_THREAD];
  int s;
  int dum = 0;
  void *retval;
  buffer = 0;
  if(rwlock_init(&rwl) !=0){
	printf(1,"rwlock_init error\n");
	exit();
  }
  for(int i = 0 ; i < NUM_THREAD/2 ; i++){
	s = thread_create(&t[i*2],reader,(void*)dum);
	if(s != 0){
		printf(1,"thread_create_reader error\n");
		exit();
	}
    s = thread_create(&t[(i*2)+1],writer,(void*)dum);
    if(s != 0){ 
        printf(1,"thread_create_writer error\n");
        exit();
    }  
	
  }
  for(int i = 0 ; i < NUM_THREAD ; i++){
    s = thread_join(t[i],&retval);
    if(s != 0){ 
        printf(1,"thread_join error\n");
        exit();
    }   
  }
  exit();
}               
```
The result show that writing works fine(Always write buffer+1) and reading works fine(they can read same thing too.).           
Through the above test, it can be seen that reader-writer lock works fine.
