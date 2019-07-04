## Memory Structure
xv6에서는 memory virtualization이 paging 방식으로 구현되어 있으며, stack, heap, data, code과 같은 user memory space를 생성할 때 low virtual address부터 필요한 만큼 메모리를 할당하여 쌓아 올리는 방식으로 생성한다. 

이 중 stack을 할당할 때는 고정 크기인 `PGSIZE` (4096) bytes를 한번에 할당하고, 이 stack 아래에는 같은 크기의 guard page가 있어 다른 영역을 침범하는 것을 막는다. 중요한 점은 이렇게 하나의 stack을 위해 할당되는 메모리 크기가 고정되어있다는 것이다.

<br>

### Stack Allocation & Deallocation
Thread를 위한 독립적인 user stack 공간을 할당해줘야 한다. 이 영역에 mapping되는 physical memory를 할당하는 것은 어렵지 않지만, 문제는 worker thread들이 master thread (process)와 address space를 공유하기 때문에 크게 두 가지 문제가 발생한다.
1. 새로 할당되는 memory의 virtual address는 기존의 master thread나 다른 worker thread들이 사용하는 virtual address와 겹치지 않아야 한다.
2. Worker thread가 실행되었다가 종료될 때 사용하던 memory가 제대로 dellocated 되고, 이런 deallocated된 virtual address space들은 reusable 해야 한다. 만약 그렇지 않다면 space가 있는데도 thread를 생성하지 못하는 상황이 발생할 수 있다.

1, 2번 문제를 해결하기 위해 다음과 같은 방식으로 thread user stack을 allocate, deallocate 하기로 했다.

<br>

#### Thread가 생성될 때
thread가 새로 만들어지면 우선 master thread의 virtual address space 상에서 다른 thread에게 allocated 되었다가 deallocated되어 생긴 using memory 사이의 empty space가 있는 지를 확인한다. 

<br>

- Empty Space가 있다면 그 empty space에 새로운 thread의 user stack과 다른 영역의 침범을 막기 위한 guard page를 생성한다.

![](https://lh3.googleusercontent.com/7KQFNow9dxi_QHiH5KHfHuBLy3y80livBQclWdDeNvZDHnnDxBEJaJfzxjSOqjxNn0rp0mmPg0ZJ "figure 1")

<br>


- Empty space가 없다면 master thread의 memory size를 늘려 다른 thread가 사용하고 있는 highest address 다음부터 1과 같이 stack과 guard page를 할당한다.

![](https://lh3.googleusercontent.com/tVMuo9HqLg4g7syMnwnHl7emw6rICJ-lS6fxk6Ro8trwbeN2zv-Wq_MxWQUfkpWNJhYLQLbRmrt3 "figure 2")

<br>
	
이렇게 할당된 공간의 시작 주소를 저장하여 나중에 thread가 정리될 때 deallocation이 용이하도록 한다.

<br>

#### Thread가 정리될 때
저장되어있는 user stack의 주소를 이용해 deallocation 작업을 한 뒤, 이 empty space가 using space들 사이에 있다면, 이 주소를 master thread (process) 에 empty space로 저장한다.

![](https://lh3.googleusercontent.com/mM8qY2eHtOTjBf9UJPRBe8PejsiOu4HhGduFydauxpGlltIGf8vPt4i-ZfRH84bsmqWHxgRar9Ug "figure3")
<br>
 
User stack 하나를 만들기 위해 할당해줘야 하는 공간의 크기는 항상 같기 때문에 이 방식을 이용하면 thread들이 서로의 stack을 침범할 일도 없고, memory space가 낭비되는 일도 없다. 

<br>

### Heap Allocation
모든 thread들은 address space를 공유하기 때문에 메모리를 동적으로 할당할 때도 그 공간들이 서로를 침범하는 일 없이 작동해야 한다. 
이 때는 기존의 방식대로 항상 현재 address space에서 할당된 highest address memory 위에 할당한다.  Heap과 stack이 연속적으로 할당될 때 메모리는 다음과 같을 것이다.

<br>

![](https://lh3.googleusercontent.com/Cb8IQnisysdO7bj_OVQqeLrojUo20ssK6OwTD1XWp9BMzGGLXzAcmUN9UTa6XmAbsSc9ux9WoUXb "Figure3-1")
<br>

여기서 virtual memory에 할당된 highest address memory 정보는 항상 highest master thread가 가지고 있으며, 모든 thread의 memory 작업이 lock을 걸고 이 data를 update시키기 때문에 synchronization 문제는 없다.


#### 문제점
동적으로 memory를 할당했다가 free했을 때 중간에 비게 되는 부분은 재사용이 불가능하게 되어 낭비된다. heap을 위에서부터 내려오게 만드는 방식으로 바꾸면 이런 문제를 상당부분 해결할 수 있을 것으로 보이지만, 이번 프로젝트에서는 이것까지 구현하지는 못했다.

<br>

## Thread 관리 방식

여기서는 만들어진 thread를 어떻게 관리하는 지에 대해 설명하겠다.

<br>

### Terms
설명하기에 앞서 용어를 새로 정의하겠다.
- 어떤 thread의 master는 그 thread를 생성한 thread 혹은 process를 의미한다.
-  어떤 thread의 highest master는 더 이상 master가 없을 때까지 계속해서 master를 찾았을 때 가장 위에 있는 master를 의미한다.

highest master 개념은 thread 안에서 thread를 호출하는 corner case를 효과적으로 처리하기 위해 고안했다.

<br>

### Linked Thread List 

관리의 편의성을 위해 같은 address space를 공유하는 thread들 끼리는 linked list 형태로 연결되도록 했다. Thread들은 그들의 master, 만약 있다면 master의 master, master의 master의 master 들과 모두 address space를 공유한다.

또한, list 상에서 어떤 thread는 자신의 master보다 thread의 앞쪽에 위치할 수 없다. 이 규칙에 따르면 자연스럽게 그 thread 집단의 highest master가 가장 앞쪽에 올 수 밖에 없다.

또한, delete 작업이 잦으므로 이를 효율적으로 수행하기 위해 doubly linked list 형태로 구현했다.

그림으로 나타내면 다음과 같다.

<br>

![](https://lh3.googleusercontent.com/PbPeH87LrHJyumNiJ1ErZ57Fw9fB1bm-qtKGwAbH7wuMWqJDsDE2K2p24p8PzzhIBc5z5pjv-hdK "Figure 3-2")
<br>

##### worker thread가 다시 thread를 만드는 경우
위의 최종 상태에서 process1의 thread2가 thread를 새로 만드는 경우, thread는 master의 뒤에 들어가므로 아래와 같은 상태가 된다.

![](https://lh3.googleusercontent.com/bLS1XLg2fCYiHSeE2ctgzv25-jLGYHqPnu3e51cs1wi1QIx23FV91sfkSO2BT42dnQD2SDiDHn5a "Figure 3-3")

<br>

### Thread의 생성
Thread가 생성되면 그 Thread는 address space를 공유하는 다른 thread들의 linked list에 들어가게 되는데, 위치는 master의 바로 다음이다.

<br>

### Thread의 제거
Thread가 종료되면 linked list에서 제거된다.

<br>

### Highest master의 역할

Highest master의 역할은 크게 두 가지로 나누어진다.

<br>

#### 1. Shared Data Synchronization

기본적으로 thread들이 공유하는 자원에 대한 정보는 Synchronization이 필요하다. 하지만 이런 값이 변경될 때마다 모든 thread의 정보를 update하는 것은 overhead가 너무 크다.

그래서 이런 정보들이 변경될 때마다, highest master thread의 data만 update 되고 다른 worker thread들이 이런 정보가 필요할 때는 highest master의 값을 읽어오기로 했다.

- Virtual memory에 할당된 memory size (proc 구조체의 sz)
- Stride Scheduling mode인 경우, highest master만 stride, path 값을 가지고 할당된 cpu share를 다른 thread들에게 분배한다.
- [Thread가 정리될 때](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/light-weight-process-%28thread%29-milestone2-implementation-documentation#thread%EA%B0%80-%EC%A0%95%EB%A6%AC%EB%90%A0-%EB%95%8C) 에서 생긴 중간에 비어있는 thread stack을 위한 공간에 대한 정보.

<br>

#### 2. Deallocation Responsibilty

- master thread는 다른 thread들이 종료되었을 때, 그들에게 독립적으로 할당된 resource들을 정리할 책임을 진다. 
- 또한 master thread가 종료될 때 아직 실행중인 worker thread들이 있다면 그들을 모두 종료시키고 resource까지 정리한 뒤 완전히 종료된다.

<br>

### Thread의 Scheduling 방식
같은 address space를 공유하는 thread들끼리는 Scheduling 방식을 공유한다.

<br>

#### Stride Scheduling 방식으로 돌고 있을 때
	
- Thread들이 각각 path와 stride 값을 가지고 실행 기회를 받는 것이 아니라 highest master 하나만 path, stride 값을 가지며 실행 기회를 받을 수 있다. 
- Highest master가 실행 기회를 받았을 때는 Round Robin 방식으로 thread list의 thread들에게 실행 기회를 고르게 분배한다.

<br>

####  Thread가 MLFQ Scheduling 방식으로 돌고 있을 때
- Thread들 각각이 process인 것처럼 queue에 들어가서 실행 기회를 받는다.

## Implementation details


<br>

### Data Structure & Variables

<br>

#### thread_t in types.h

    typedef  uint  thread_t;
    
types.h에 thread를 식별하는 데 필요한 thread_t type을 정의하였다. 현재로서는 thread id (tid) 만 가지고도 충분하리라 판단되어 uint로 선언하였다.

<br>
 

#### struct proc in proc.h

    struct  proc {
       .
       .
       .
       .
       .
    
    uint originalbase;
    
    thread_t tid;
    
    void* retval;
    
    struct  proc* master;
    
    uint emptystacks[NPROC];
    
    int emptystackcnt;

    struct proc* prev_thread;

    struct proc* next_thread;

    struct proc* turn;
    
    };

Thread를 구현하고 관리하기 위해 다음과 같은 field들이 추가되었다.

<br>

- thread list에 필요한 field
	-  `prev_thread`: thread list에서 이전 thread를 가리키는 값 
	-  `next_thread`: thread list에서 다음 thread를 가리킨다.	
- worker thread들이 사용하는 field
	- `originalbase`: thread의 stack을 위해 할당해준 memory의 base address (stack base address - PGSIZE(4096), guard page 때문) 
	- `thread_t tid`: thread를 식별할 id
	- `retval`: thread인 경우 thread_exit으로 return한 value를 thread_join이 호출되기 전까지 저장하기 위한 변수
	- `master`: 해당 thread의 master thread

<br>

- highest master thread들이 사용하는 field
	- `emptystacks`: 원래는 thread의 stack으로 사용되었지만, 사용이 끝나 master thread의 virtual memory 상에서 중간에 비어있게 된 empty space들의 base address들을 저장. 이 부분에 대해서는 [Stack Allocation & Deallocation](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/light-weight-process-%28thread%29-milestone2-implementation-documentation#stack-allocation-deallocation)에서 설명했다.
	- `emptystackcnt`: 위에서 언급한 empty space들의 수
	- `turn`: 해당 thread list 안에서 다음에 실행 기회를 받을 thread

<br> 

#### nexttid in proc.c
```
uint nexttid = 1;
```

또한 unique한 thread id를 할당해주기 위해 변수 `nexttid`를 추가했다. tid 부여 방식은기본적으로 xv6에서 `nextpid`로 pid를 부여하는 방식과 동일하다. tid는 1부터 시작한다.

<br>

#### memlock in proc.c

```
struct spinlock memlock;
```

thread들이 memory를 변경하는 작업을 할 때, data race 문제가 발생할 수 있으므로 이 때 사용할 lock을 새로 선언했다.

<br>

### Basic LWP Operations
다음과 같은 basic LWP operation들이 `proc.c`에 구현되었다.

<br>

#### thread_create

```
int
thread_create(thread_t * thread, void * (start_routine)(void *), void *arg)
{
  struct proc *np;
  struct proc *curproc = myproc();
  struct proc *hmaster;
  int i = 0;
  uint sz = 0;
  uint sp = 0;
  
  //Allocate proc struct & kernel spaces
  if((np = allocproc()) == 0){
    return -1;
  }
  --nextpid;
    
  hmaster = get_highest_master(curproc);
  acquire(&memlock);
  curproc->sz  = hmaster->sz;
  sz = curproc->sz;
  if(hmaster->emptystackcnt > 0){
    // Found empty stack space
    sz = hmaster->emptystacks[--hmaster->emptystackcnt];
  }

  //allocates two pages of memory, one for thread user stack and one for guard page
  if((sz = allocuvm(curproc->pgdir, sz, sz + 2*PGSIZE)) == 0)
    goto bad;
  if(curproc->sz < sz){
    curproc->sz = sz;
    hmaster->sz = sz;
  }
  release(&memlock);
  //share page table of master thread
  np->pgdir = curproc->pgdir;

  //set other values
  np->master = curproc;
  *np->tf = *curproc->tf;
  np->sz = sz;
  np->originalbase = sz - 2 * PGSIZE;
  np->pid = curproc->pid;
  switchuvm(curproc);

  // //make guard page
  clearpteu(np->pgdir, (char*)(sz - 2*PGSIZE));

  // //put arguments and fake return address
  sp = np->sz;
  *((uint*)(sp - sizeof(uint))) = (uint)arg;
  *((uint*)(sp - 2 * sizeof(uint))) = 0xffffffff;
  sp-= 2 * sizeof(uint);
  
  np->tf->esp = sp;
  np->tf->ebp = sz;
  np->tf->eip = (uint)start_routine;

  for(i = 0; i < NOFILE; i++)
    if(curproc->ofile[i])
      np->ofile[i] = filedup(curproc->ofile[i]);
  np->cwd = idup(curproc->cwd);

  safestrcpy(np->name, curproc->name, sizeof(curproc->name));
  *thread = nexttid++;
  np->tid = *thread;
  
  //thread Linkedlist operation
  acquire(&ptable.lock);
  
  if(curproc->next_thread){
    curproc->next_thread->prev_thread = np;
  }
  np->prev_thread = curproc;
  np->next_thread = curproc->next_thread;
  curproc->next_thread = np;

  np->state = RUNNABLE;
  np->schedmode = curproc->schedmode;
  if(np->schedmode == 2){
    // If scheduling mode is mlfq, then put it in the queue
    insertafter(headers[0], allocmlfqnode(np));
  }
  np->pathlevel = getminpathlevel();

  release(&ptable.lock);
  return 0;

  bad:
    return -1;
}
```

`thread_create`함수는 calling process를 master thread로 하는 worker thread를 생성하는 함수로서 기존의 `fork` 함수와 비슷하다. 다만 차이가 있다면 calling process는 thread의 master가 된다는 것이며 master thread의 pgdir을 복사하는 것이 아니라 공유함으로써 address space를 공유하며 control flow의 시작점이 `start_routine`이라는 것이다. 
- thread 또한 schedulable한 entity이므로, 기존 시스템에 쉽게 녹아들 수 있게 `proc` 구조체에 정보를 저장한다.
- thread의 stack allocation은 [Stack Allocation & Deallocation](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/light-weight-process-%28thread%29-milestone2-implementation-documentation#stack-allocation-deallocation) 에서 설명했던 방식으로 구현하였다.
- control flow가 `start_routine`부터 `arg`를 인자로 실행하도록 하게 하기 위하여 기존의 `exec` 함수에서 하던 방식처럼 eip 값을 바꾸고, calling convention에 따라 stack에 인자를 넣어주었다.
- `pid`값은 pthread의 구현을 따라 master thread와 같도록 했으며, unique한 tid값을 부여하고, 인자로 받은 `thread`가 가리키는 값에 이 tid 값을 저장한다. 
- 새로 만들어진 thread의 scheduling mode는 master thread의 scheduling mode를 그대로 따르며, MLFQ scheduling 방식으로 돌아가고 있었다면 새로 만들어진 thread를 Queue에 넣는다.

<br>

#### thread_exit

 ```
void
thread_exit(void *retval)
{
  struct proc *curproc = myproc();
  int fd;

  // Close all open files.
  for(fd = 0; fd < NOFILE; fd++){
    if(curproc->ofile[fd]){
      fileclose(curproc->ofile[fd]);
      curproc->ofile[fd] = 0;
    }
  }

  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;

  // Save return value in the proc struct
  curproc->retval = retval;
  // cprintf("retval: %d\n", (int)(retval));
  acquire(&ptable.lock);
  wakeup1(curproc->master);
  wakeup1(curproc->parent);

  // Jump into the scheduler, never to return
  curproc->state = ZOMBIE;
  sched();
  panic("zombie exit");
}
```

thread_exit은 기존의 exit 함수와 상당 부분 비슷하다. 다른 점이라면 worker thread가 반환한 값을 나중에 master thread가 받을 수 있도록 임시적으로 `proc` 구조체의 `retval`에 저장한다는 것과, 이렇게 `ZOMBIE` 상태가 된 thread의 resource들은 parent process가 아닌 master thread가 정리한다는 점이다.

<br>

#### thread_join

```
int
thread_join(thread_t thread, void **retval)
{
  struct proc *curproc = myproc();
  struct proc *p;
  int found = 0;
  
  acquire(&ptable.lock);
  for(;;){
    p = curproc->next_thread;
    while(p){
      if(p->tid == thread && p->master == curproc){
        // cprintf("found tid: %d\n", (int)p->tid);
        found = 1;
        if(p->state == ZOMBIE){
          dealloc_thread(p);

          //pass return value of the thread to the argument retval
          *retval = p->retval;
          p->retval = 0;
          release(&ptable.lock);
          return 0;
        }
      }
      p = p->next_thread;
    }
    if(!found || curproc->killed){
      // Not found the thread of such a id, or master thread has already been killed.
      release(&ptable.lock);
      return -1;
    } 

    // Wait for the worker thread to exit
    sleep(curproc, &ptable.lock);
  }
  return 0;
}
```

`thread_join`은 상당부분 기존의 `wait`과 비슷하다. `ptable.proc` 에서 calling process를 master로 가지고, 인자로 받은 `thread`를 tid로 가지는 thread를 찾는다.
여기의 구현에서는 thread의 master만 해당 thread에 대해 join할 수 있도록 했다.
- 만일 thread가 실행을 끝냈다면 return value 값을 받고 resource deallocation 작업을 진행한다. 
- 실행이 끝나지 않았다면 끝날 때까지 `SLEEPING` 상태로 기다린다.
- 조건을 만족하는 thread를 찾지 못했거나 calling thread가 이미 kill을 맞았다면 -1을 return한다.

<br>

### 기존 System calls 관련

#### exit in proc.c

```
void
exit(void)
{
  struct proc *curproc = myproc();
  struct proc *p;
  int fd;
  int found = 0;
  // cprintf("pid: %d in exit, name: %s\n", curproc->pid, curproc->name);
  if(curproc == initproc)
    panic("init exiting");

  acquire(&ptable.lock);

  // If there is worker thread not joined by master thread,
  // then terminate it and deallocate resources
  if(curproc->master)
    release(&ptable.lock);
  else{
    for(;;){
      p = curproc->next_thread;
      found = 0;
      while(p){
        if(p->state == ZOMBIE)
          dealloc_thread(p);
        else{
          found = 1;
          p->killed = 1;
          if(p->state == SLEEPING)
            p->state = RUNNABLE;
        }
        p = p->next_thread;
      }
      if(!found){
        release(&ptable.lock);
        break;
      }
      sleep(curproc, &ptable.lock);
    }
  }

  // Close all open files.
  for(fd = 0; fd < NOFILE; fd++){
    if(curproc->ofile[fd]){
      fileclose(curproc->ofile[fd]);
      curproc->ofile[fd] = 0;
    }
  }

  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;

  acquire(&ptable.lock);

  // Parent might be sleeping in wait().
  if(curproc->parent)
    wakeup1(curproc->parent);
  
  //master thread might be sleeping
  if(curproc->master){
    if(!curproc->killed)
      get_highest_master(curproc)->killed = 1;
    wakeup1(get_highest_master(curproc));
  }

  // Pass abandoned children to init.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->parent == curproc){
      p->parent = initproc;
      if(p->state == ZOMBIE)
        wakeup1(initproc);
    }
  }

  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  sched();
  panic("zombie exit");
}
```

master thread가 생성한 모든 worker thread들을 pthread_join을 호출하여 정리하지 않고 종료되는 경우 master thread의 page table 및 address space가 모두 deallocated되는 경우 worker thread들은 master thread의 address space와 page table을 공유하고 있었기 때문에 정상적인 실행이 불가능해지고, 이것은 치명적인 오류로 이어진다.

그렇기 때문에 highest master thread가 종료될 때 정리되지 않은 worker thread들이 있다면 그에 대한 처리를 `exit`에서 해주도록 했다.

1. worker thread가 실행을 끝내고 `ZOMBIE` 상태일 때
	worker thread에게 할당했던 독립적인 resource들만 정리해주면 된다. 
2. worker thread가 아직 실행중일 때 (`RUNNABLE`, `SLEEPING`)
worker thread의 `iskilled` flag를 1로 바꾸고, `SLEEPING` 상태일 수 있으니 깨운 뒤, `SLEEPING` 상태로 worker thread가 종료되기를 기다린다.

또한 2번의 경우 나중에 worker thread가 종료될 때 자고 있는 highest master thread를 깨워주어야 하므로 이에 대한 처리 또한 추가했다.

<br>

#### fork in proc.c
```
int
fork(void)
{
  int i, pid;
  struct proc *np;
  struct proc *curproc = myproc();
  struct proc* hmaster; //, *p;

  // Allocate process.
  if((np = allocproc()) == 0){
    return -1;
  }
  acquire(&ptable.lock);

  hmaster = get_highest_master(curproc);

  curproc->sz = hmaster->sz;
  for(i=0; i<hmaster->emptystackcnt; i++){
    np->emptystacks[i] = hmaster->emptystacks[i];
  }
  np->emptystackcnt = hmaster->emptystackcnt;

  // Copy process state from proc.
  if((np->pgdir = copyuvm2(curproc->pgdir, curproc->sz)) == 0){
    kfree(np->kstack);
    np->kstack = 0;
    np->state = UNUSED;
    return -1;
  }
  
  np->sz = curproc->sz;
  np->parent = curproc;
  *np->tf = *curproc->tf;

  // Clear %eax so that fork returns 0 in the child.
  np->tf->eax = 0;

  for(i = 0; i < NOFILE; i++)
    if(curproc->ofile[i])
      np->ofile[i] = filedup(curproc->ofile[i]);
  np->cwd = idup(curproc->cwd);

  safestrcpy(np->name, curproc->name, sizeof(curproc->name));

  pid = np->pid;


  np->state = RUNNABLE;
  np->turn = np;
  np->schedmode = 0;
  np->pathlevel = getminpathlevel();
  np->tid = 0;
  //np->path = getminpath();
  
  release(&ptable.lock);

  return pid;
}
```
thread가 호출한 fork로 만들어진 자식 process는 thread들과 address space를 공유하지 않고 독립적으로 실행된다. 즉, 부모 thread의 virtual address를 그대로 복사하는데 여기서 stack dealloation 으로 인해 중간에 빈 공간이 있을 수 있다. 그런 경우에는 기존의 `copyuvm`이 아닌 새로 정의한 `copyuvm2`를 사용했다.

또한 부모의 empty stack (thread stack deallocation으로 생긴 비어있는 공간)에 대한 정보 또한 그대로 받는다.

여기서 약간 우려되는 부분은 fork를 해서 부모의 virtual address memory를 그대로 복사할 때 fork를 호출한 thread의 stack 이외에 다른 thread들의 stack들도 복사한다는 사실이다.

그렇기 때문에 계속 이런식으로 fork와 thread_create를 반복하다 보면 memory가 부족해지는 시점이 올 것이다.

<br>

####  copyuvm2 in vm.c

```
pde_t*
copyuvm2(pde_t *pgdir, uint sz)
{
  pde_t *d;
  pte_t *pte;
  uint pa, i, flags;
  char *mem;

  if((d = setupkvm()) == 0)
    return 0;
  for(i = 0; i < sz; i += PGSIZE){
    if((pte = walkpgdir(pgdir, (void *) i, 0)) == 0)
      panic("copyuvm: pte should exist");
    if(!(*pte & PTE_P))
      continue;
    pa = PTE_ADDR(*pte);
    flags = PTE_FLAGS(*pte);
    if((mem = kalloc()) == 0)
      goto bad;
    memmove(mem, (char*)P2V(pa), PGSIZE);
    if(mappages(d, (void*)i, PGSIZE, V2P(mem), flags) < 0) {
      kfree(mem);
      goto bad;
    }
  }
  return d;

bad:
  freevm(d);
  return 0;
}
```
기본적으로 기존의 `copyuvm` 함수와 거의 동일하지만, `pgdir` 에서 memory space가 할당되지 않은 부분은 건너뛰고 복사한다.

<br>

#### Exec in exec.c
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
  oldpgdir = 0;

  if(curproc->killed)
    return -1;
  sleep_other_threads(curproc);

  begin_op();

  if((ip = namei(path)) == 0){
    end_op();
    cprintf("exec: fail\n");
    return -1;
  }
  ilock(ip);
  pgdir = 0;

  // Check ELF header
  if(readi(ip, (char*)&elf, 0, sizeof(elf)) != sizeof(elf))
    goto bad;
  if(elf.magic != ELF_MAGIC)
    goto bad;

  if((pgdir = setupkvm()) == 0)
    goto bad;

  // Load program into memory.
  sz = 0;
  for(i=0, off=elf.phoff; i<elf.phnum; i++, off+=sizeof(ph)){
    if(readi(ip, (char*)&ph, off, sizeof(ph)) != sizeof(ph))
      goto bad;
    if(ph.type != ELF_PROG_LOAD)
      continue;
    if(ph.memsz < ph.filesz)
      goto bad;
    if(ph.vaddr + ph.memsz < ph.vaddr)
      goto bad;
    if((sz = allocuvm(pgdir, sz, ph.vaddr + ph.memsz)) == 0)
      goto bad;
    if(ph.vaddr % PGSIZE != 0)
      goto bad;
    if(loaduvm(pgdir, (char*)ph.vaddr, ip, ph.off, ph.filesz) < 0)
      goto bad;
  }
  iunlockput(ip);
  end_op();
  ip = 0;

  // Allocate two pages at the next page boundary.
  // Make the first inaccessible.  Use the second as the user stack.
  // And take note of the original base address of space for stack
  sz = PGROUNDUP(sz);
  curproc->originalbase = sz;
  if((sz = allocuvm(pgdir, sz, sz + 2*PGSIZE)) == 0)
    goto bad;
  clearpteu(pgdir, (char*)(sz - 2*PGSIZE));
  sp = sz;

  // Push argument strings, prepare rest of stack in ustack.
  for(argc = 0; argv[argc]; argc++) {
    if(argc >= MAXARG)
      goto bad;
    sp = (sp - (strlen(argv[argc]) + 1)) & ~3;
    if(copyout(pgdir, sp, argv[argc], strlen(argv[argc]) + 1) < 0)
      goto bad;
    ustack[3+argc] = sp;
  }
  ustack[3+argc] = 0;

  ustack[0] = 0xffffffff;  // fake return PC
  ustack[1] = argc;
  ustack[2] = sp - (argc+1)*4;  // argv pointer

  sp -= (3+argc+1) * 4;
  if(copyout(pgdir, sp, ustack, (3+argc+1)*4) < 0)
    goto bad;

  // Save program name for debugging.
  for(last=s=path; *s; s++)
    if(*s == '/')
      last = s+1;
  safestrcpy(curproc->name, last, sizeof(curproc->name));

  // Commit to the user image.
  oldpgdir = curproc->pgdir;
  curproc->pgdir = pgdir;
  curproc->sz = sz;
  curproc->tf->eip = elf.entry;  // main
  curproc->tf->esp = sp;
  switchuvm(curproc);
  if(!curproc->master){
    // If curproc is master, then kill other threads and wait for them to be deallocated, and clean up page table.
    dealloc_other_threads(curproc);
    freevm(oldpgdir);
  }
  else{
    // Otherwise, just kill master and
    dealloc_other_threads(curproc);
  }
  return 0;

 bad:
  if(pgdir)
    freevm(pgdir);
  if(ip){
    iunlockput(ip);
    end_op();
  }
  return -1;
}
```
Exec이 실행되면 calling thread를 제외한 thread list의 다른 thread들은 종료되고 자원이 정리된다. 또한 그 이후부터 calling thread는 독립적인 process가 된다.

Exce 함수는 `proc.c`가 아닌 `exec.c`에 선언되어있어, `proc.c`의 lock이나 함수를 사용하는 데 제한이 많아 proc.c에 이를 도와줄 새로운 함수를 선언했다.

`Exec`함수가 실행되면 일단 다른 thread가 실행되는 것을 막기 위해 `sleep_other_threads` 함수로 다른 thread들을 재운다. 이 과정이 없다면 여러 개의 thread들이 `exec`을 거의 동시에 호출한 경우 하나의 thread가 `exec`을 실행하던 중 context switch가 일어나 서로가 서로의 자원을 정리하는 일이 발생할 수도 있다.

그 후 exec에 필요한 새로운 resource들을 할당하고 실행할 준비가 끝나면 `dealloc_other_threads`로 위에서 재웠던 다른 thread들을 완전히 정리한다.

<br>

#### sleep_other_threads
```
void
sleep_other_threads(struct proc* self)
{
  struct proc * p;
  acquire(&ptable.lock);
  p = get_highest_master(self);
  cprintf("SLEEP: %d,\n", self->pid);
  while(p){
    if(p!=self && p->state == RUNNABLE){
      p->state = SLEEPING;
    }
    p = p->next_thread;
  }
  release(&ptable.lock);
}
```

인자로 넘겨준 thread가 속한 thread list들의 다른 모든 thread들을 `SLEEPING` 상태로 만든다.

<br>

#### dealloc_other_threads in proc.c
인자로 넘겨준 thread가 속한 thread_list들의 다른 모든 thread들을 종료시키고, 그들의 자원까지 정리한 뒤 return한다.
```
void
dealloc_other_threads(struct proc* hmaster){
  struct proc* p;
  int found;

  acquire(&ptable.lock);
  if(hmaster->master){
    p = get_highest_master(hmaster);
    hmaster->parent = p->parent;
    p->parent = hmaster;
    if(hmaster->next_thread)
      hmaster->next_thread->prev_thread = hmaster->prev_thread;
    if(hmaster->prev_thread)
      hmaster->prev_thread->next_thread = hmaster->next_thread;
    hmaster->prev_thread = hmaster->next_thread = 0;
    hmaster->master = 0;
    p->killed = 1;
    if(p->state == SLEEPING)
      p->state = RUNNABLE;
    release(&ptable.lock);
    wait();
  }
  else{
    for(;;){
      p = hmaster->next_thread;
      found = 0;
      while(p){
        p->state = ZOMBIE;
        if(p->state == ZOMBIE)
          dealloc_thread(p);
        else{
          found = 1;
          p->killed = 1;
          if(p->state == SLEEPING)
            p->state = RUNNABLE;
        }
        p = p->next_thread;
      }
      if(!found){
        release(&ptable.lock);
        break;
      }
      sleep(hmaster, &ptable.lock);
    }
  }
}
```
여기서 크게 두 가지 경우가 있을 수 있다.

#### 1. 호출한 thread가 highest master thread인 경우
`thread_join`에서처럼 for문을 돌면서 worker thread들의 `killed` flag를 1로 바꾸고, 종료될 때까지 기다렸다가 resource를 정리하면 된다.

이렇게 하면 callling thread는 종료 시에 자신을 정리해 줄 parent가 있을 것이므로 아무 문제가 없다.

<br>

#### 2. 호출한 thread가 highest master thread가 아닌 경우
만일 이 경우에 위에서처럼 무작정 다른 thread들을 종료시키면 문제가 발생한다.

이 thread가 나중에 종료되었을 때 resource 정리는 누가 해줄 것인가? 

원래 worker thread의 resource는 highest master가 정리해줬지만, 여기서 highest master를 죽였고, parent도 없기 때문에 정리를 해줄 대상이 애매해진다.

<br>

#### solution for 2
두 가지 측면으로 나누어서 설명하겠다.
##### 1. thread 정리 측면
- 먼저 highest master thread의 parent를 calling process를 바꾼 뒤, calling thread는 기존에 속해있던 thread list에 제거한다. 
- 그 후 highest master를 죽이면 highest master가 calling thread를 제외한 다른 모든 thread들을 종료시키고 resouce또한 정리한 뒤 종료된다.

##### 2. 추후 calling thread의 정리
calling thread의 parent를 기존 highest master thread의 parent로 바꾸면 calling thread가 종료될 때 zombie process가 되지 않고, 그 parent가 정리해준다. 

<br>

#### sys_sbrk in sysproc.c
Sbrk로 heap memory를 할당하는 방식은 [Memory Structure](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/light-weight-process-%28thread%29-milestone2-implementation-documentation#memory-structure) 에서 설명한 방식으로 작동한다.

    int
    
    sys_sbrk(void)
    
    {
    
	    int addr;
    
	    int n;
    
      
    
	    if(argint(0, &n) <  0)
	    
		    return  -1;
	    
	    addr =  growproc(n) - n;
	    
	    if(addr <  0)
	    
		    return  -1;
	    
	    return addr;
    
    }


`sysproc.c`의 `sys_sbrk` 함수에서는 `growproc`을 이용해 메모리를 할당하고 있었다.
여기서 `growproc`이 반환한 주소 값을 할당한 메모리의 시작 주소로 반환하는 방식이었다.

이런 방식이 process 하나가 혼자서 address space를 사용할 때는 아무 문제가 없었지만, 이제는 heap을 같이 사용하는 thread들이 있을 수 있으므로 concurrency 문제가 있을 것으로 생각되어 `growproc` 함수를 수정했다.

또한 기존의 `proc` 구조체의 `sz`값을 읽는 방식이 아니라 `growproc`의 반환값을 이용해 memory 시작 주소를 만드는 방식으로 변경했다.

<br>

#### growproc in proc.c

```
int
growproc(int n)
{
  uint sz;
  struct proc *curproc = myproc();
  struct proc* master;

  acquire(&memlock);
  master = get_highest_master(curproc);
  sz = master->sz;

  if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  curproc->sz = sz;
  if(curproc->master)
    master->sz = sz;
  release(&memlock);
  switchuvm(curproc);
  return sz;
}
```

메모리 관련 작업을 하는 동안 다른 thread가 메모리 관련 작업을 하지 못하도록 lock을 걸고, [Synchronization Responsibiilty](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/light-weight-process-%28thread%29-milestone2-implementation-documentation#shared-data-synchronization)에서 얘기했던 것처럼, highest master에 저장되어있는 memory size 정보를 기준으로 메모리 할당 작업을 한 뒤, highest master의 `sz` 값을 update 해준다.

<br>

#### fetchint, fetchstr, argptr in syscall.c
마찬가지로 현재 memory의 할당된 size 정보는 highest master가 가지고 있으므로, boundary check를 할 때 프로세스 자신의 값이 아니라 highest master의 `sz` 값을 이용하도록 수정했다.

```
int
fetchint(uint addr, int *ip)
{
  struct proc *curproc = myproc();
  if(curproc->master)
    curproc->sz = get_highest_master(curproc)->sz;
  if(addr >= curproc->sz || addr+4 > curproc->sz)
    return -1;
  *ip = *(int*)(addr);
  return 0;
}
```

```
int
fetchstr(uint addr, char **pp)
{
  char *s, *ep;
  struct proc *curproc = myproc();

  if (curproc->master)
    curproc->sz = get_highest_master(curproc)->sz;

  if(addr >= curproc->sz)
    return -1;
  *pp = (char*)addr;
  ep = (char*)curproc->sz;
  for(s = *pp; s < ep; s++){
    if(*s == 0)
      return s - *pp;
  }
  return -1;
}
```

```
int
argptr(int n, char **pp, int size)
{
  int i;
  struct proc *curproc = myproc();
  if(curproc->master)
    curproc->sz = get_highest_master(curproc)->sz;

  if(argint(n, &i) < 0)
    return -1;
  if(size < 0 || (uint)i >= curproc->sz || (uint)i+size > curproc->sz)
    return -1;
  *pp = (char*)i;
  return 0;
}
```
<br>

#### Kill in proc.c


모든 master, worker thread들이 같은 `pid`를 공유하기 때문에, `kill` system call을 호출하면 해 thread 집단은 모두 종료되어야 한다.

```
int
kill(int pid)
{
  struct proc *p, *hmaster;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid){
      hmaster = get_highest_master(p); 
      hmaster->killed = 1;

      // Wake process from sleep if necessary.
      if(hmaster->state == SLEEPING)
        hmaster->state = RUNNABLE;
      release(&ptable.lock);
      return 0;
    }
  }
  release(&ptable.lock);
  return -1;
}
```

모든 thread를 찾아 `killed` flag를 바꿔줄 필요 없이, 해당하는 `pid`의 thread 하나를 찾으면 그 thread의 highest master thread를 kill 하면 자연스럽게 모든 thread가 종료된다.

만일 highest master가 자고 있다면 깨워 준다.

<br>

#### Pipe
- `thread_create`에서 master thread의 file descriptor를 worker thread로 복사하는 작업을 해주었다.

```
   .
   .
   .

  for(i = 0; i < NOFILE; i++)
    if(curproc->ofile[i])
      np->ofile[i] = filedup(curproc->ofile[i]);
  np->cwd = idup(curproc->cwd);
 
  .
  .
  .
```

이 부분은 fork와 같다.

<br>

#### Sleep
`Sleep` 에서는 딱히 바꿀 부분이 없었다. 단지 thread를 kill 하는 부분들에서 thread가 자고 있다면 깨워주도록 했다. 

<br>

#### Scheduling
#####  Terms

글을 읽기에 앞서 알아둬야할 용어들이 있다.

-   fixedshare 프로세스 : cpu_share콜을 호출하여 정해진 portion of cpu를 할당받는 프로세스
-   mlfq 프로세스: run_MLFQ 콜을 호출하여 MLFQ scheduling 방식으로 cpu share를 할당받는 프로세스
-   default 프로세스: 위의 두 경우에 해당하지 않는 일반적인 프로세스

Project2의 [Scheduler implementation](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/mlfq-and-stride-scheduler-milestone2#virtual-manager-process) 에서 설명했듯이 이 코드의 Scheduler에서는 default process와 mlfq process들은 각각의 독립적인 `stride`와 `path`를 가지고 실행 기회를 받는 것이 아니라,  Default VMP, MLFQ VMP가 존재하며 이들이 `stride`, `path` 값을 가지고 받은 실행 기회를 분배하는 방식으로 작동한다. Fixed share process는 독립적인 `stride`와 `path`를 가지고 실행 기회를 받는다. 

이 scheduler에 대한 충분한 이해가 있다고 가정하고 설명하겠다.

Scheduling 방식이 stride 방식인 경우 Worker Thread들은 master thread의 cpu share를 나눠 쓰며, MLFQ 방식인 경우 각각의 thread가 독립적인 process인 것처럼 queue에 들어가 실행 기회를 받는다.

Stride Scheduling 방식인 경우 highest master thread만 stride와 path를 가지며 실행 기회를 받았을 때, worker thread들에게 실행 기회를 분배하거나 자신이 실행되는데 이 방식으로는 RR (Round Robin) 방식으로 돌도록 했다.

구체적인 동작 방식은 아래에서 설명하도록 하겠다.

<br>

#### cpu_share in proc.c

```
int 
cpu_share(int n)
{
  struct proc *p;
  int totalfixedshare = 0;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->schedmode == 1 && (p->state == RUNNABLE || p->state == SLEEPING) && !p->master)
      totalfixedshare += p->fixedshare;
  }

  if(n <= 0 || totalfixedshare  + n > 20){
    release(&ptable.lock);
    return -1;
  }
  p = get_highest_master(myproc());
  p->fixedshare = n;
  p->path = getminpath();
  while(p){
    if(p->schedmode == 2)
      delete(p->mnode);
    p->schedmode = 1;
    p = p->next_thread;
  }
  release(&ptable.lock);
  return 0;
}
```
cpu_share를 호출하면 calling thread뿐만 아니라 calling thread와 address space를 공유하는 다른 모든 thread들의 scheduling mode도 바뀌어야 한다.

이 때 [Shared Data Synchronization](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/light-weight-process-%28thread%29-milestone2-implementation-documentation#shared-data-synchronization) 에서 설명한 것처럼 highest master의 `schedmode`, `path`, `fixed share` 값만 바꿔주었다.

<br>

#### run_MLFQ in proc.c
```
int
run_MLFQ()
{
  // struct mlfqnode* m;
  struct proc* p = myproc();
  struct proc* hmaster;

  acquire(&ptable.lock);
  if(!headers[0])
    initmlfq();
  if(mlfqvmp.path == -1)
    mlfqvmp.path = getminpath();
  hmaster = get_highest_master(p);
  
  //put all the threads in the queue
  while(hmaster){
    hmaster->schedmode = 2;
    insertafter(headers[0], allocmlfqnode(hmaster));
    hmaster = hmaster->next_thread;
  }
  release(&ptable.lock);
  return 0;
}
```
마찬가지로 highest master의 `schedmode` 값을 바꿔준뒤,
calling thread를 포함한 sibling thread들이 모두 독립적인 entity로서 queue에 들어가도록 했다.

<br>

#### updatevals in proc.c
```
void 
updatevals()
{
  struct proc *p, *hmaster;
  double min = -1;
  double min2 = -1;
  int totalfixedshare = 0;
  defaultvmp.highpr = 0;
  fixedmin = 0;
  int mlfqcnt = 0;
  int mastercnt = 0;
  // int pathlevel;
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->state == RUNNABLE){
      if(!p->master){
        mastercnt++;
      }
      hmaster = get_highest_master(p);
      if(hmaster->schedmode == 0){
        if(min2 == -1 || hmaster->pathlevel< min2)
        {
          min2 = hmaster->pathlevel;
          defaultvmp.highpr = hmaster;
        }
      }
      else if(hmaster->schedmode == 1){
        if(!p->master)
          totalfixedshare += p->fixedshare;
        if(min == -1 || hmaster->path < min){
          fixedmin = hmaster;
          min = hmaster->path;
        }
      }
      else{
        mlfqcnt++;
      }
    }
  }
  // if(mastercnt > 0)
  //   cprintf("# of master: %d\n", mastercnt);
  if(defaultvmp.highpr){
    defaultvmp.highpr->path = defaultvmp.path;
  }
  if(mlfqcnt){
    if(mlfqvmp.path == -1)
      mlfqvmp.path = getminpath();
    defaultvmp.stride = (double)100 / (double)(80 - totalfixedshare);
  }
  else{
    mlfqvmp.path = -1;
    defaultvmp.stride = (double)100 / (double)(100 - totalfixedshare);
  }
  mlfqvmp.highpr = choosebymlfq();
}
```
updatevals에서는 세 집단 (default, fixed share, MLFQ processes) 에서 각각 실행 우선순위가 가장 높은 process를 뽑는데, 이 때 default, fixed share의 경우 worker thread는 존재하지 않는 것처럼 highest master에 대해서만 비교를 수행하였다.

MLFQ processes에 대해서는 queue 안에 들어있는 모든 thread들에 대해 작업을 수행하여 highest master thread, worker thread 모두가 실행기회를 독립적으로 받을 수 있도록 했다.

<br>

#### scheduler in proc.c
```
void
scheduler(void)
{
  struct proc *p, *q;
  struct cpu *c = mycpu();
  c->proc = 0;
  int found;
  
  for(;;){
    // Enable interrupts on this processor.
    sti();

    // Loop over process table looking for process to run.
    acquire(&ptable.lock);
    //for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    while((p = choosebystride()) !=0){
      found = 0;
      if(p->schedmode == 0){
        q = p->turn;
        while(1){
          if(!q)
            q = p;
          if(q->state == RUNNABLE){
            found = 1;
            p->turn = q->next_thread ? q->next_thread : p;
            break;
          }
          q = q->next_thread;
          if(q == p->turn)
            break;
        }
        if(!found)
          continue;
        defaultvmp.path += defaultvmp.stride;
        p->pathlevel+=1;
        p = q;
        // cprintf("default: %d\n", (int)(defaultvmp.path));
      }
      else if(p->schedmode ==1){
        // cprintf("11111\n");
        q = p->turn;
        while(1){
          if(!q)
            q = p;
          if(q->state == RUNNABLE){
            found = 1;
            p->turn = q->next_thread ? q->next_thread : p;
            break;
          }
          q = q->next_thread;
          if(q == p->turn)
            break;
        }
        if(!found)
          continue;
        p->path += (double)(100/(double)p->fixedshare);
        p = q;
        // cprintf("fixed: %d\n", (int) (p->path));
      }
      else if(p->schedmode == 2){
        mlfqvmp.path+= (double)mlfqvmp.stride;
        mlfqvmp.slice_cnt++;
        p->mnode->exec_time+=1;
        mlfqvmp.tick_cnt++;
        // cprintf("tick: %d %d\n", mlfqvmp.tick_cnt, (int)mlfqvmp.path);
        if(mlfqvmp.slice_cnt >= mlfqvmp.slice[p->mnode->level] || p->state != RUNNABLE){
          if(p->mnode->exec_time >= mlfqvmp.allottime[p->mnode->level]){
            lowerlevel(p->mnode);
            p->mnode->exec_time = 0;
          }
          else{
            remove(p->mnode);
            insertBefore(headers[p->mnode->level +1], p->mnode);
          }
          mlfqvmp.slice_cnt = 0;
          mlfqvmp.highpr = 0;
        }
        if(mlfqvmp.slice_cnt== 100){
          mlfqvmp.slice_cnt= 0;
          priorityboost();
        }
      }

      // Switch to chosen process.  It is the process's job
      // to release ptable.lock and then reacquire it
      // before jumping back to us.
      c->proc = p;
      switchuvm(p);
      p->state = RUNNING;
      swtch(&(c->scheduler), p->context);
      switchkvm();

      // Process is done running for now.
      // It should have changed its p->state before coming back.
      c->proc = 0;
    }
    release(&ptable.lock);

  }
}
```
실행할 process가 선택되었을 때,
#### 1. 만일 그 process가 default나 fixed share scheduling mode로 작동하고 있다면 
이 경우 선택된 process는 항상 highest master이다.
그 프로세스를 바로 실행하는 것이 아니라, `proc` 구조체의  `turn`에 저장된  thread들 중 실행 우선순위가 가장 높은 thread부터 시작하여 실행 가능한 thread를 찾을 때까지 thread list를 순회한다.

실행 가능한 thread를 찾으면 `turn` 값을 update하고 그 thread에게 실행기회를 준다.

한 바퀴를 다 돌았는데도 실행 가능한 thread가 없다면 process 선택을 다시 한다.

<br>

#### 2. 만일 그 thread가 MLFQ scheduling mode로 작동하고 있다면

그냥 그 thread에게 실행기회를 준다.

<br> 

#### corner case
##### 만일 worker thread가 다시 worker thread를 만들었을 때
worker thread는 단순히 자신의 master thread의 cpu share를 나눠 쓰는 것이 아니라, highest master의 cpu share를 나누어 쓴다.
즉, highest master가 같아 같은 thread list에 들어있는 thread들끼리는 같은 cpu share를 가지게 된다. 

<br>

### 그 밖의 함수들
#### dealloc_thread in proc.c
```
int

dealloc_thread(struct proc* worker){

	struct proc* hmaster;

	if(!worker->master)

		return  -1;

  

	hmaster =  get_highest_master(worker);

	kfree(worker->kstack);

	worker->kstack  =  0;

	worker->pid  =  0;

	worker->parent  =  0;

	worker->master  =  0;

	worker->name[0] =  0;

	worker->killed  =  0;

	worker->state  = UNUSED;

	worker->emptystackcnt  =  0;

	worker->turn  =  0;

	worker->tid  =  0;

	worker->mnode  =  0;

	worker->fixedshare  =  0;

	worker->retval  =  0;

	deallocuvm(worker->pgdir, worker->originalbase  +  2*PGSIZE, worker->originalbase);

	  

	acquire(&memlock);

	if(worker->originalbase  +  2* PGSIZE < hmaster->sz){

		hmaster->emptystacks[hmaster->emptystackcnt++] = worker->originalbase;

	}

	else{

		hmaster->sz  -=  2  * PGSIZE;

	}

	worker->originalbase  =  0;

	release(&memlock);

	//delete from the thread linked list

	if(worker->prev_thread)

		worker->prev_thread->next_thread  = worker->next_thread;

	if(worker->next_thread)

		worker->next_thread->prev_thread  = worker->prev_thread;

	worker->prev_thread  =  0;

	worker->next_thread  =  0;

	return  0;

}
```
`dealloc_thread`는 thread의 resource deallocation 작업을 해주는 함수이다. proc 구조체의 값을 초기화해주는 것 뿐만 아니라 thread가 사용하던 user stack을 deallocate해주고, thread list에서 해당 thread를 제거하는 작업까지 진행한다.

<br>

#### get_highest_master in proc.c

```
struct proc*
get_highest_master(struct proc* p)
{
  struct proc * q;
  q = p;
  while(q->master){
    q = q->master;
  }
  return q;
}
```
인자로 받은 thread의 highest master를 return.
만일 인자로 받은 thread가 highest master라면 자신을 return.

<br>

## Test 
test_thread2.c로 테스트를 진행했다. 결과는 다음과 같다.
![](https://lh3.googleusercontent.com/Vg_P4bPXm1RXwKgcskBPfohfOSNZSeHrxDch8Vc8bKtKtVe74rXc4Nlt53-f9bK6QVe4UTTKFHqD "Figure 4-1")![](https://lh3.googleusercontent.com/tcIHu-XlKGBO6pAJtHJl-_tvLjK8FvlamPcBtc-uOSVGRt_xOBpixxvfLe8r4IpV3r5UQQfXrnNC "Figure 4-2")
![](https://lh3.googleusercontent.com/cpLgelVInAGwHNDFfwVRsAj1r_m5a8vfibFaWnm-j35ycBXGmyUU_CWvbQ3rsjqCEAHpu7BOQT0B "Figure 4-3")
basictest에서 숫자가 0부터 9가 아닌 역순에 가깝게 나온 이유는 highest master thread가 thread list를 순회하면서 순서대로 worker thread에게 기회를 주는데, 나중에 생성된 thread일수록 list의 앞쪽에 위치하므로 이런 결과가 나왔다고 생각된다.


