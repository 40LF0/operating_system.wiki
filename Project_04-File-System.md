Project_04 File System
====================
**The document should include design, implementation,and solved problem.

#  1. Milestone 1
---------------------
1. Goal: Expand the maximum size of a file.

2. Design to expand the maximum size of a file.
> Original inode consists of 12 direct block and 1 single indirect block.        
> To expand the maximum size of a file, our new inode consists of 10 direct block , 1 single indirect block, 1 double indirect block and 1 triple indirect block.     
> By our new inode structure, maximum size of file is (1*10 + 128 + 128 * 128 + 128 * 128 * 128)1024 byte.(Block size is 1KB. 32bit data system.)    
                    
3. implementation for expanding the maximum size of a file.
> To implement our new file structure, What we need to do is:
> 1. change inode structure.
> `uint addrs[NDIRECT+1];`-> `uint addrs[NDIRECT+3];`     
> 2. Originally mkfs initializes the file system to have fewer than 1000 free data blocks, too few to show off the changes we'll make. Modify param.h to set FSSIZE to:
    `#define FSSIZE       40000  // size of file system in blocks`      
> 3. change on disk file format.
> Value of NDIRECT is changed from 12 to 10.
> Value of MAXFILE is changed to 
> (NDIRECT + NINDIRECT + ( NINDIRECT * NINDIRECT )+( NINDIRECT * NINDIRECT * NINDIRECT ))
> ( which is 1*10 + 128 + 128 * 128 + 128 * 128 * 128).      
> Change on disk inode structure(dinode) `uint addrs[NDIRECT+1];`-> `uint addrs[NDIRECT+3];`   
> 4. change bmap function and itrunc function to store and access our new file system.     
> For both bmap and itrunc function, double indirect and triple indirect part should be inserted as follow:    
```
static uint
bmap(struct inode *ip, uint bn)
{
  uint addr, *a, addr_d, addr_t;
  struct buf *bp;
  if(bn < NDIRECT){
  ...
  }
  bn -= NDIRECT;
  if(bn < NINDIRECT){
    // Load indirect block, allocating if necessary.
  ...
  }
  bn -= NINDIRECT;
  if(bn < NINDIRECT*NINDIRECT){        // double indirect part !!!!!!! 
    // Load double indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
	addr_d = bn / NINDIRECT;
    a = (uint*)bp->data;
    if((addr = a[addr_d]) == 0){ 
      a[addr_d] = addr = balloc(ip->dev);
      log_write(bp);
    }   
    brelse(bp);
	bp = bread(ip->dev, addr);
	a = (uint*)bp->data;
	bn = bn % NINDIRECT;
	if((addr = a[bn]) == 0){
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
	return addr;
  }
  bn -= NINDIRECT*NINDIRECT;    
  if(bn < NINDIRECT*NINDIRECT*NINDIRECT){        // triple indirect part !!!!!!!      
    // Load triple indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT+2]) == 0)
      ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    addr_t = bn /(NINDIRECT*NINDIRECT);
    a = (uint*)bp->data;
    if((addr = a[addr_t]) == 0){
      a[addr_t] = addr = balloc(ip->dev);
      log_write(bp);
    }   
    brelse(bp);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    bn = bn & (NINDIRECT*NINDIRECT);
	addr_d = bn / NINDIRECT;
    if((addr = a[addr_d]) == 0){ 
      a[addr_d] = addr = balloc(ip->dev);
      log_write(bp);
    }   
    brelse(bp);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    bn = bn % NINDIRECT;
    if((addr = a[bn]) == 0){ 
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }   
    brelse(bp);
	return addr;
  }
 
  panic("bmap: out of range");
}
```
```
static void
itrunc(struct inode *ip)
{
  int i, j, k;
  struct buf *bp;
  uint *a,addr_d,addr_t;
  for(i = 0; i < NDIRECT; i++){
  ...
  }
  if(ip->addrs[NDIRECT]){
  ...
  }
  if(ip->addrs[NDIRECT+1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);         // double indirect part !!!!!!! 
    a = (uint*)bp->data;
	for(i = 0; i < NINDIRECT ; i++){
	  if(a[i]){
		addr_d = a[i];
		brelse(bp);
		bp = bread(ip->dev, addr_d);
		a = (uint*)bp->data;	
		for(j = 0; j < NINDIRECT; j++){
		  if(a[j])
			bfree(ip->dev, a[j]);
		}
		brelse(bp);
		bfree(ip->dev, addr_d);
		bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
		a = (uint*)bp->data;
	  }
	}
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+1]);
    ip->addrs[NDIRECT+1] = 0;
  }
  if(ip->addrs[NDIRECT+2]){        // triple indirect part !!!!!!! 
    bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
    a = (uint*)bp->data;
    for(k = 0; k < NINDIRECT ; k++){
	  if(a[k]){
		addr_t = a[k];
        brelse(bp);
        bp = bread(ip->dev, addr_t);
        a = (uint*)bp->data;
		for(i = 0; i < NINDIRECT ; i++){
		  if(a[i]){
			addr_d = a[i];
			brelse(bp);
			bp = bread(ip->dev, addr_d);
			a = (uint*)bp->data;
			for(j = 0; j < NINDIRECT; j++){
			  if(a[j])
			    bfree(ip->dev, a[j]);
		    }
			brelse(bp);
			bfree(ip->dev, addr_d);
			bp = bread(ip->dev, addr_t);
			a = (uint*)bp->data;
		  }
		}
		brelse(bp);
        bfree(ip->dev, addr_t);
        bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
        a = (uint*)bp->data;
	  }
    }
	brelse(bp);
	bfree(ip->dev, ip->addrs[NDIRECT+2]);
	ip->addrs[NDIRECT+2] = 0;
  }
  ip->size = 0;
  iupdate(ip);
}
```
4. solve problem for expanding the maximum size of a file. (test_file.c)         
> 1. To check creating a large file, i make test case which is "1.create test".              
> "1.create test" test wheather os can create 16MB size file.( 1024 * 1024 * 16 )          
> test result show that my implantation can create 16MB size file successfully.          
> In terminal window, we can see file creating is success.          
           
> 2. To check Read a large file correctly, i make test case which is "2.read test".              
> "2.read test" test wheather os can read and write 16MB size file.                    
> test result show that my implantation can read and write 16MB size file successfully.          
> In terminal window, we can see file reading is success every 100bytes.          
                             
> 3. To check create and remove file correctly, i make test case which is "3.stress test".    
> "3.stress test" test wheather os can create and remove 16MB size file 4 times.
> test result show that my implantation can create and remove 16MB size file 4 time successfully.
> In terminal window, we can see file creating and deleting are success every 100bytes.          

#  2. Milestone 2-1
---------------------
1. Goal: Implement the pread, pwrite system call          
                
2. Design to implement the pread, pwrite system call.                   
> pread and pwrite is simmilar to read and write syscall.           
> Unlike "read, write syscall", "pread, pwrite syscall" can access file with input offset value. That means we don't have to access data sequentially.          
> We can get pread and pwrite easily by modifing "automatially getting read and write file offset part" of  read and write.
             
3. implementation the pread, pwrite system call.
> filepread and filepwrite are for pread, pwrite system call just like fileread and filewrite are for read and write syscall.       
> 1. filepread and filepwrite function.  
```
int
fileread(struct file *f, char *addr, int n)
{
...
    if((r = readi(f->ip, addr, f->off, n)) > 0)
      f->off += r;
...
}
// Read from file f.
int
filepread(struct file *f, char *addr, int n, int off)
{
...
    r = readi(f->ip, addr, off, n);
...
}
```
> In filepread, we can get offset by input, and we don't have to update file's offset.
```
int
filewrite(struct file *f, char *addr, int n)
{
...
      if ((r = writei(f->ip, addr + i, f->off, n1)) > 0)
        f->off += r;
...
}
int
filepwrite(struct file *f, char *addr, int n,int off)
{
  ...
  int offset = off;
  ...
      if ((r = writei(f->ip, addr + i, offset, n1)) > 0)
        offset += r;
  ...
}
```
> In filepwrite, we can get offset by input, and we don't have to update file's offset.
> 2. Implement pread, pwrite system call.            
> Wrapper functions for pread, pwrite system call are sys_pread and sys_pwrite.  
> We can implement pread, pwrite system call in os as usual. (ex change syscall.h, syscall.c ...)
            
4. solve problem for implementing pread, pwrite system call. (test_pfile.c)         
> 1. To check pwrite syscall, i make test cases which are "test_pwrite1()",test_pwrite2()", and test_pwrite3()".              
> "test_pwrite1()" test wheather pwrite syscall works correctly when there are no write and read syscall(which change file offset.) about pwrite's filedescriptor.                          
> "test_pwrite2()" test wheather pwrite syscall works correctly when used with write syscall.               
> "test_pwrite3()" test wheather pwrite syscall works correctly when writing more than 1536 bytes.             
> All three test result show that pwrite syscall can works correctly.
           
> 2. To check pread syscall, i make test cases which are "test_pread1()",test_pread2()".              
> "test_pread1()" test wheather pread syscall works correctly when there are no write and read syscall(which change file offset.) about pwrite's filedescriptor.                               
> "test_pread2()" test wheather pwrite syscall works correctly when used with read syscall.                        
> All two test result show that pwrite syscall can works correctly.  

#  3. Milestone 2-2
---------------------
1. Goal: Implement a thread-safe read and write user library          
                
2. Design to Implement a thread-safe read and write user library.                   
> 1. design thread_safe_guard type
>> Thread safety is guaranteed through the thread_safe_guard structure.
>> By `int fd`, we map thread_safe_guard structure to file descriptor.
>> By read_write lock`rwlock_t rw`, we can make guaranteed thread_safe read and write syscall.
>> we need function to init and destory thread_safe_guard.
> 2. design thread_safe_pwrite and thread_safe_pread
>> thread_safe_pwrite is protected from writelock and thread safe_pread is protected from readlock.
3. Implement a thread-safe read and write user library.
> 1. Implement thread_safe_guard type
```
typedef struct{
  rwlock_t rw; 
  int fd; 
}thread_safe_guard;

thread_safe_guard* 
thread_safe_guard_init
(int fd){
	thread_safe_guard* safe_guard;
	safe_guard = malloc(sizeof(thread_safe_guard));
	safe_guard->fd = fd;
	rwlock_init(&safe_guard->rw);
	return safe_guard;
}
void thread_safe_guard_destroy(thread_safe_guard *file_guard){
	free(file_guard);
}
```
> 2. Implement thread_safe_pread and thread_safe_pwrite function
```
int 
thread_safe_pread
(thread_safe_guard* file_guard, void* addr, int n, int off){
	int p;
	rwlock_acquire_readlock(&file_guard->rw);
	p = pread(file_guard->fd,addr,n,off);
	rwlock_release_readlock(&file_guard->rw);
	return p;
}
int 
thread_safe_pwrite
(thread_safe_guard* file_guard, void* addr, int n, int off){
	int p;
    rwlock_acquire_writelock(&file_guard->rw);
    p = pwrite(file_guard->fd,addr,n,off);
    rwlock_release_writelock(&file_guard->rw);
    return p;
}   
```
4. solve problem for implement a thread-safe read and write . (test_tsf.c)   
> 1. To check thread-safe pread and pwrite works correctly , i make test file name test_tsf.c.
> There are 5 writers and 5 readers.
> The writer saves a value including a unique 1000 digit in an arbitrary location (0~4 offset) in the file.
> The reader reads the value of the unique position (ex reader3 reads only the information of position 3).
> And test show sequence of reading and writing.
> By observing the sequence, we can figure out that concurrency is being preserved! 
> Because reader always read updated value!

