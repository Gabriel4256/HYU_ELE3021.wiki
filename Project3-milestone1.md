## Process vs Thread 

<br>

Process는 running program을 abstraction한 것이고, 
Thread는 running program을 abstraction할 수 있는 또 다른 schedulable한 entity이지만,  기반이 된 process 및 다른 thread들과 많은 부분을 공유한다.

### 공유하는 것들
- Code
- Data
- Heap
- 열려있는 파일 등 resource

### 공유하지 않는 것들
- 동작하고 있는 상태(control flow)
- Stack (kernel, user)
- Scheduling을 위한 resource

### Thread의 장점
- low overhead
	fork로 자식 프로세스를 만드는 것과 비교했을 때, page table을 새로 만들지 않고 master thread의 것을 공유하기 때문에 page table 생성에 따른 overhead가 없다.
	

<br>
## Posix Thread  
### 주요 함수들

#### pthread_create
```
int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *), void *arg);
```
calling process의 thread를 새로 생성하는 함수

##### arguments
thread: 만들어진 thread를 인식하기 위한 id
attr: 만들어질 thread의 attribute 정보를 담고 있는 변수, NULL값이면 default attributes로 만들어진다.
start_routine: thread의 main function, thread는  이 주소부터 user code를 실행한다. 
arg: start를 호출할 때 사용할 argument들

##### return value

성공할 시: 0

실패할 시
- EAGAIN: 새로운 쓰레드를 만들기 위해 필요한 resource가 부족하거나, thread 개수 제한을 초과했을 때
- EFAULT: thread나 attr이 invalid한 pointer일 때 
- EINVAL: attr이 제대로 initialized되지 않았을 때

<br>

#### pthread_join
```
int pthread_join(pthread_t thread, void **ret_val);
```
이 함수를 호출한 calling thread는 target thread가 끝날 때까지 기다린다. 하나의 target thread에 대해서는 하나의 thread만 이 함수를 호출할 수 있다.

##### arguments
thread: 끝나길 기다릴 target thread
ret_val: 종료된 thread가 pthread_exit 혹은, return으로 전달한 값에 대한 pointer.

##### return value
성공할 시: 0
실패할 시: -1
errno 값
EDEADLK: deadlock이 있는 경우
EINVAL: 인자로 전달된 thred 값이 invalid
ESRCH: target thread가 running 상태가 아닐 때
EFAULT: ret_val이 invalid pointer일 때

<br>

#### pthread_exit
```
void pthread_exit(void *ret_val);
```
calling thread를 종료시키고, ret_val은 이 thread에 대해 join한 다른 thread에게 전달된다.

<br><br>

## Understanding for milestone2 
milestone2의 목표는 Linux에서 사용되고 있는 Pthread의 간소화된 버전을 xv6에 구현하는 것이다. 기존의 xv6에는 thread를 생성하고 컨트롤하기 위한 프로시저가 따로 없는 것으로 보인다.

어떤 process의 thread를 만들 때의 과정들
thread는 독립적인 execution entity이므로, 새로운 프로그램이 실행된 것처럼 프로세스를 새로 만든다. 하지만, 특정 부분들에 있어서는 일반적인 프로세스와 다르다.
- Page Table
    process와 thread는 address space를 공유하기 때문에 page table 또한 공유한다.
    그렇기 때문에 새로 만들어지는 thread들의 page table은 새로 할당할 필요 없이 기존 process의 page table을 쓰면 된다.
 
- Stack
    thread는 각각 독립적인 kernel stack 및 user stack을 가진다. 그렇기 때문에 thread가 새로 만들어질 때마다 stack이 새로 만들어져야 한다. 하지만 thread는 master process와 page table을 공유하기 때문에 이렇게 새로 만들어지는 stack은 기존 process가 사용 중인 virtual address와 겹치지 않도록 할당해주어야 한다. 당연히 독립적인 esp를 가진다.
- Context
    thread는 process와 독립적인 control flow를 가지므로 process와 다른 독립적인 context를 가진다. 그렇기 때문에 context를 저장하기 위한 resource가 필요하고, context thread가 처음 만들어질 때 eip는 pthread_create에서 인자로 받은 start_routine이 가리키는 곳의 주소이다.   

- Resources
	이렇게 thread를 위해 독립적으로 할당된 resource들은 종료 후, master thread의 thread_join에 의해 정리된다.

<br>

## Rough Design for Milestone2
thread도 결국은 독립적인 schedulable & executable entitiy이기 때문에, 기존에 process가 사용하던 proc 구조체에 정보를 저장하기로 했다. 단지, 추가적인 정보를 저장하기 위해 필드를 추가했다.

<br>

##### Data structure

    struct  proc {
    
    uint sz; // Size of process memory (bytes)
    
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
    
    int sched_turn;
    
    };

proc 구조체에 다음과 같은 field들을 추가하자.
- worker thread들이 사용하는 field
	- `originalbase`: thread의 stack을 위해 할당해준 memory의 base address (stack base address - PGSIZE(4096), guard page 때문) 
	- `thread_t tid`: thread를 식별할 id
	- `retval`: thread인 경우 thread_exit으로 return한 value를 thread_join이 호출되기 전까지 저장하기 위한 변수
	- `master`: 해당 thread의 master thread
- master thread들이 사용하는 field
	- `emptystacks`: 원래는 thread의 stack으로 사용되었지만, 사용이 끝나 master thread의 virtual memory 상에서 중간에 비어있게 된 부분들에 대한 virtual address. 이 부분에 대해서는 implementation detail에서 더 자세히 설명하도록 하겠다. 
	- `emptystackcnt`: 위에서 언급한 empty stack들의 수
	- `sched_turn`: sheduling 방식이 stride 방식일 때, 어떤 thread가 실행기회를 받을 차례인지 저장하기 위한 변수, `ptable.proc`의 index를 기준으로 하자. 추후에 fairness를 좀 더 개선하기 위해 따로 worker thread들을 위한 Queue를 만들수도 있다. 

<br>

##### Overall Design

- Thread들 간 연결성
scheduling 관련 syscall(`cpu_share`, `run_MLFQ`) 이나 `exit`, `kill` 등을 호출할 때 한 thread가 다른 thread들에 영향을 주는 경우가 있다. 이 경우 worker thread들은 `proc` 구조체에서 같은 `master` 값을 가지고, 이 값으로 master thread를 찾거나 sibling thread에게 쉽게 접근할 수 있고, 역으로 master thread도 worker thread를 쉽게 찾을 수 있다.

- Thread가 생성될 때
`thread_create`에 의해 thread가 생성되면 worker thread는 master thread와 page table은 공유하고, 독립적으로 가져야 하는 resource들은(stack, proc 구조체, context 등) 새로 할당하여 master thread와 같은 값을 가져야 하는 것들은 복사하고, 다른 값을 가져야 하는 것들(eip, esp 등)은 그에 맞는 값을 할당함으로써 기존의 master thread와 부분적으로 resource를 공유하는 새로운 schedulable & executable entity가 만들어진다.

- Thread가 return value를 남기고 종료될 때
`thread_exit`에 의해 worker thread가 종료된다면 retval은 임시적으로 해당 thread의 proc 구조체의 retval에 저장되었다가, `thread_join`이 호출되면 저장해둔 값을 알려준다.

- Resource 정리
`kill`, `exit`, `exec`, `thread_join` 등에 의해 worker thread들에게 독립적으로 할당해준 resource들이 더 이상 필요가 없어졌을 때는 이런 resource를 다시 kernel이 사용할 수 있도록 돌려주어야 한다. 이런 cleanup process는 master process가 진행하는 것을 원칙으로 하자.

- Thread 내 추가적인 메모리 할당
`sbrk`에 의해 thread에서 추가적으로 memory를 동적으로 할당할 경우, 현재 master process가 사용하는 highest virtual address부터 시작해서 원하는 만큼의 메모리를 할당하고, 이런 메모리는 free를 호출하지 않고 종료된다면 master thread가 정리한다.

- Scheduling
기본적으로 master thread와 worker thread는 같은 scheduling 방식으로 돌아야 하므로, thread의 scheduling 방식은 master thread (process)의 방식을 따른다.
	- master thread가 stride 방식으로 동작하고 있을 때
master thread가 실행 기회를 받으면, master thread가 실행되는 것이 아니라 내부적으로 순번을 기록해 master와 worker thread가 round robin 방식으로 돌 수 있도록 해야 한다. 

	- master thread가 MLFQ 방식으로 동작하고 있을 때
각각의 worker thread들이 모두 process인 것처럼 작동시키면 된다.

<br>

### Brief Design of Basic LWP Operations 

<br>

#### thread_create

```
int thread_create (thread_t * thread, void * (*start_routine)(void *), void *arg)
```
thread_create는 다음과 같은 작업들을 수행한다.  
- allocproc 호출: thread의 kernel stack 할당 및 TCB 저장 공간 확보  
- pgdir,sz : 호출한 process와 동일, process와 address space, page table을 같이 쓴다.  
- tf: trap frame에 저장된 값들은 기본적으로 process의 trap frame에 저장된 값들을 동일하게 복사한다.  
- allocuvm 호출: memory size를 늘려 thread의 user stack을 위한 공간을 확보하고, arg로 받은 인자들을 calling convention에 맞게 집어넣는다.  
- eip: 인자로 받은 start_routine이 가리키는 곳의 주소  
- esp: user stack을 확보할 때, allocuvm이 반환한 값에서 인자들이 차지하는 만큼 -가 된다.  
- thread 인자가 가리키는 곳에 unique한 thread id를 저장하고, 같은 값을 thread의 thread_id값에도 저장.  
- state: RUNNABLE, parent: calling process, thread_id: 인자로 받은 thread  

<br>

#### thread_exit

```
void thread_exit (void *retval)
```
thread의 state: ZOMBIE 상태로 바꾸고
p->retval: 호출할 때 argument(retval) 값을 여기에 저장한다.

<br>

#### thread_join

```
int thread_join (thread_t thread, void **retval)
```
thread 값을 토대로 ptable의 schedulable entity들 중 일치하는 thread_id를 가진 thread를 찾는다.  
존재하지 않는다면 1을 return
존재한다면
1. 실행이 이미 끝났을 때 (ZOMBIE 상태일 때)
    해당 thread의 proc 구조체에 저장되어있는 retval 값을 retval 인자가 가리키는 곳에 저장하고
    thread의 kernel stack과 user stack을 free시켜주고, state를 unused로 바꾸는 등의 clenaning 작업을 한다.
2. 아직 실행중일 때 (RUNNABLE, SLEEPING 상태일 때)
    for문 안에서 호출한 프로세스를 sleep시키는데, chan값을 calling process로, lock은 ptable.lock으로 하여 sleep시킨다.
    이렇게 하면 나중에 thread가 exit될 때 calling process를 깨울 것이고 for 문을 탈출하여 retval에 thread가 return한 값을 retval에 저장하고 thread가 점유하던 resource cleaning 작업을 진행한다. 

<br>

## Actual Implementation

[Implementation documentation](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/light-weight-process-%28thread%29-milestone2-implementation-documentation)

<br>

## 테스트 결과

<br>

thread_test.c 파일로 테스트를 진행했다.

![](https://lh3.googleusercontent.com/dbmeOpJcrsdFxLCLz0-mn66_vFfGUEvwcUtKDEtwGROnHGqLg1XEwghI2ePGsG7C8iuMfSm1Izqo "test1")![](https://lh3.googleusercontent.com/pAghWzGquyhPUeWP-eoDyJpl76sFsP_jBy92GixME7Lg0UUbw6dBlwg_Hf3XaBF6zRel5U4IcVF1 "test2")

racingtest의 결과는 race condition 때문에 예상대로 실행할 때마다 다르게 나왔고, 다른 테스트도 성공적으로 통과했다.

scheduling 방식은 이번 milestone에서는 명확한 specification이 없어 기본 striding scheduler로 각각의 thread가 process인 것처럼 돌렸다.
그렇기 때문에 basictest가 예시 결과와 좀 다르게 나온 것 같다.

Scheduling에 관해서는 [Milestone2](https://github.com/Gabriel4256/HYU_ELE3021/wiki/Project3-milestone2)에서 마저 구현하도록 하겠다.
