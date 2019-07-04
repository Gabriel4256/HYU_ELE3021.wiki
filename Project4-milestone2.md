## Milestone2: Implement the sync system call
기존 xv6에서는 in-memory cache가 있어서 file에 접근하면 해당하는 disk의 block를 이 cache로 올리고, 파일을 수정하면 해당 inode의 dirty bit을 올린 다음, 가능한 한 빨리 이 변화에 대한 log를 작성하고 disk에 변화를 반영한다. 하지만 이번 milestone2에서는 sync system call을 구현하여 `sync`를 호출하거나 cache가 꽉 차서 더 이상 block을 올릴 수 없을 때만 disk에 변경 사항을 동기화 하도록 수정한다.

### Constant Modification

#### MAXOPBLOCKS in param.h

    #define  MAXOPBLOCKS  20  // max # of blocks any FS op writes

Milestone1에서 indirect level을 늘렸고, 그로 인해 2, 3-level block에 접근해서 `balloc`, `bfree`등을 하는 경우 기존보다 `log_write`의 호출 횟수가 늘어난다. 그렇기 때문에 기존의 `MAXOPBLOCKS`보다 더 많은 수의 Block를 수정할 수 있기 때문에 이것을 반영해서 `MAXOPBLOCKS` 값을 바꿔줘야 한다. 그렇지 않다면 buffer를 비워주는 시점을 제대로 계산하지 못해 buffer가 넘치는 상황이 발생할 수 있다. 실제로 test 프로그램을 그대로 돌렸을 때 cache 공간이 부족해지는 문제가 발생하는 것을 확인했다. 이 문제에 관해서는 `end_op`에서 더 자세히 설명하겠다.

<br>

#### 그렇다면 MAXOPBLOCKS 값을 얼마나 증가 시킬 것인가?

    int
    
    writei(struct inode *ip, char  *src, uint off, uint n)
    
    {

				.
				.
				.
    
	    for(tot=0; tot<n; tot+=m, off+=m, src+=m){
		    
		    bp =  bread(ip->dev, bmap(ip, off/BSIZE));
    
		    m =  min(n - tot, BSIZE - off%BSIZE);
    
		    memmove(bp->data  + off%BSIZE, src, m);
    
		    log_write(bp);
    
		    brelse(bp);
    
	    }

				.
				.
				.
    	
    }

`writei`를 호출하면 loop마다 `bmap`과 `log_write`가 한번씩 호출되고 `bmap`은 기존 xv6에서는 1-level indirect일 때 최대 3번(`balloc` x 2 + `log_write`), 수정 후에는 3-level indirect일 때 최대 7번 (`balloc` x 4 + `log_write` x 3) 번 block을 변경하고, `log.lh.n` 값을 변경하게 된다.

즉 수정 전에는 `writei`에서 loop 당 최대 4번, 수정 후에는 8번이다. 그렇기 때문에 최악의 경우를 고려하여 기존의 값을 두 배 증가시켰다. 사실 이것은 정말 극단적인 경우까지 생각해서 고친 것이기 때문에 대부분의 경우 buffer를 다 채우지 않고 `sync`가 진행될 것이다.

또한, 이 값이 바뀜으로써 자연스럽게 Buffer와 log 공간의 size도 커졌지만, 이것이 프로그램에 문제를 일으키는 것 같지는 않다.

<br>

#### filewrite in file.c

    int
    
    filewrite(struct file *f, char  *addr, int n)
    
    {
			    .
			    .
			    .
		    
	    int max = ((MAXOPBLOCKS-1-3-4) /  2) *  512;
	    
			    .
			    .
			    .

    }

또한 이 같은 변화에 맞춰서 `file.c`에 있는 `filewrite`에서 한번에 write할 수 있는 max 크기를 계산하는 부분 또한 수정했다. 
최대 indirect level이 1->3으로 늘어났기 때문에 indirect block으로 인해 일어날 수 있는 block modification의 수가 1 -> 3으로 늘었고, allocation blocks로 인한 modification 또한 indirect level의 증가로 인해 2->4로 증가했다. 그렇기 때문에 위와 같이 고쳤다.

<br>

### Struct Modification

#### struct log in log.c

    struct log {
    
		    .
		    .
		    .
    
	    int sync_chan;
    
    };

`sync`를 호출한 경우, 만일 어떤 thread가 `begin_op`를 호출하고 FS system call을 실행 중이라면 이것이 끝나기를 기다렸다가 동기화 작업을 진행해야 한다. 이런 경우 sleep하는 방식을 선택했는데, 기존의 `begin_op`에서 사용하던 것처럼 `&log`를 그대로 sleeping channel로 사용하면 `sync`함수를 호출한 thread뿐만 아니라 `begin_op`에서 잠들었던 thread들이 실행될 수 있는 조건이 아닌데도 일어나게 되므로, 이것을 분리해서 새로운 sleeping channel을 만들고자 `sync_chan` field를 `log struct`에 추가했다.

<br>

### Function Modification 

#### begin_op in log.c

begin_op에서는 현재 실행 중인 FS system call execution의 수를 나타내는 `log.outstanding`와 현재 cache에서 변경된 block 수를 나타내는 `log.lh.n`을 이용하여, 다음 FS system call이 들어왔을 때 `LOGSIZE`를 넘을 가능성이 있는지 판별한다. 하지만 Milestone1에서 inode의 indirect level depth를 늘리면서 더 많은 수의 block을 수정할 가능성이 생겨 위에서 설명했던 것처럼 `MAXOPBLOCKS` 값을 수정했다.

buffer가 가득 차는 것을 체크하고 `sync`하는 것은 `end_op`에서 처리해주도록 했고, 기존의 `log.commiting`을 그대로 사용하기 때문에 `begin_op`에서는 달리 고칠 것이 없었다.

<br>

#### end_op in log.c

    void
    
    end_op(void)
    
    {
    
	    int do_commit =  0;
    
	    acquire(&log.lock);
    
	    log.outstanding  -=  1;
	    
	    if(log.outstanding  ==  0){
	    
		    if(log.lh.n  + MAXOPBLOCKS > LOGSIZE){
	    
			    do_commit =  1;
	    
			    log.committing  =  1;
	    
		    }
	    
		    wakeup(&log.sync_chan);
	    
	    }
	    
	    if(!log.committing)
	    
		    wakeup(&log);
	    
	    release(&log.lock);
	    
	      
	    
	    if(do_commit){
	    
		    // call sync w/o holding locks, since not allowed
	    
		    // to sleep with locks.
	    
		    sync();
	    
	    }
    
    }

log를 작성하고 disk에 동기화 시키는 작업은 현재 block을 수정중인 FS system call이 없을 때, 즉 `log.outstanding` 값이 0일 때만 실행한다. 이렇게 하는 이유는 만일 block을 수정중인 FS system call이 있을 때 동기화 작업을 하면 실행중인 fs system call들의 변경사항이 온전히 반영되지 않을 확률이 높기 때문이다.

또한 어떤 FS system call도 `begin_op`와 `end_op` 사이에서 `MAXOPBLOCKS`을 초과하는 수의 block을 수정할 수 없기 때문에, 이를 이용하면 다음 FS system call이 들어와 block을 수정할 때, cache가 넘칠 가능성이 있는지를 판단할 수 있다.

<br>

**buffer가 넘칠 가능성이 있다고 판단될 때** 

do_commit을 1로 바꿔 disk로 sync 작업이 일어날 수 있도록 하고, `log.committing`을 1로 바꿈으로써 더 이상 추가적으로 새로운 FS system call이 block을 수정하지 않도록 `begin_op`에서 막을 수 있게 한다.

<br>

**wakeup process**

`log.outstanding` 값이 0일 때는 block을 수정 중인 thread들이 끝나기를 `SLEEPING` 상태로 기다리고 있는 sync calling thread가 있을 수 있기 때문에 깨워준다. (이런 thread들은 `&log.sync_chan` 채널에 잠들어있다.)

또한, `log.commiting` 값이 0일 때는 cache에 여유 공간이 있다는 의미이므로 begin_op에서 SLEEPING 상태인 thread들을 깨워준다. (이런 thread들은 `&log` 채널에 잠들어있다.)

그 후 lock을 풀고 `do_commit` flag가 켜져 있다면 `sync`를 호출해서 cache와 memory의 동기화 작업을 한다.

또한 `sync`가 `log.committing`을 1로 바꿀 수 있으므로 `log.committing` 값을 체크해 panic을 일으키는 부분을 제거했다.


<br>
 

#### sync in log.c

    int
    
    sync(void)
    
    {
    
	    if(log.lh.n  >  0){
    
		    acquire(&log.lock);
    
		    log.committing  =  1;
    
		    while(log.outstanding){
    
			    // wait until log.outstanding becomes 0
    
			    sleep(&log.sync_chan, &log.lock);
    
		    }
    
		    release(&log.lock);
    
      
    
		    commit();
    
      
    
		    acquire(&log.lock);
    
		    log.committing  =  0;
    
		    wakeup(&log);
    
		    release(&log.lock);
    
		    return  0;
    
	    }
    
	    return  -1;
    
    }

sync 함수에서는 lock을 잡고, `log.committing` 값을 1로 바꿔 더 이상 새로운 FS system call이 block을 수정하지 못하도록 막은 뒤, `log.outstanding` 값이 0이 될 때까지 `&log.sync_chan`을 채널로 하여 잠든다. 그 후, `log.outstanding` 값이 0이 되었을 때 end_op에서 이 thread를 깨울 것이고, 그 때 lock을 잡고 일어나서 `log.outstanding` 값이 0이라면 `commit`함수를 호출하여 log를 disk에 쓰고, block들의 변경 사항들을 disk에 반영한 뒤, 다시 `log.committing` 값을 0으로 바꾸고 `begin_op`에서 자면서 기다리고 있을 수 있는 thread들을 깨운 뒤 return한다.
이 `sync`함수는 disk write를 완전히 끝내고 return하기 때문에 return하기까지 시간이 좀 걸릴 수 있다.

<br>

#### get_log_num in log.c

    int
    
    get_log_num(void)
    
    {
    
	    return  log.lh.n;
    
    }

`get_log_num`은 현재 log에 있는 변경된 block 수인 `log.lh.n` 값을 반환한다. read작업만 하기 때문에 굳이 lock을 잡을 필요는 없을 것이라 생각했다.