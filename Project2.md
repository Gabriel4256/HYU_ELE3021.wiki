# MLFQ and Stride scheduler (Milestone 1)

MLFQ and Stride scheduler는  xv6의  default  scheduler를  기반으로  동작하며 조건에 맞게 stride scheduling 기법과 MLFQ algorithm을 사용하는 scheduler이다.

Stride 방식에서는 ticket을 통해 해당 프로세스가 cpu share를 얼마나 가져갈 것인지를 표현하고, 이것을 stride로 변환시켜 사용한다.

또한 MLFQ scheduler와의 공존을 위해 MLFQ scheduler에게도 ticket과 stride를 할당하는 방식으로 구현할 것이다.

## 티켓 재분배 조건

 - process terminated
 - new process started
 - blocked -> runnable
 - runnable -> blocked
 - call cpu_share or mlfq_run

<br>

## 티켓  분배  방식

 1. Cpu_share  콜을  호출한 runnable process들이 있을 경우

	

 - 이  경우  cpu_share  콜을  요청한  프로세스A , B, C가  각각  a% ,b% ,c% 만큼의  cpu share를  요구했다면 
	 ( 	a 	+ b + c <=20)

|         |required cpu share|tickets received|
|:---------:|:------------------:|:---------------:|
|Process A|a %          |total_tickets * a / 100|
|Process B|b %        	|total_tickets * b / 100|            |
|Process C|c %		|total_tickets * c / 100|
 2.  MLFQ_run()을 호출한 runnable process가 있을 경우
	 - 이 경우 MLFQ scheduling algorithm으로 할당하는 cpu_share를 20%로 고정시키기 위해 마치 MLFQ scheduler가 일반 프로세스인 것처럼 전체 티켓 (total_tickets)의 20% 해당하는 티켓을 주고, stride scheduler 에게 선택받을 때마다 MLFQ scheduling 방식으로 선택한 프로세스를 돌린다.
	
	 - MLFQ에게 할당되는 티켓 수는 항상 **total_tickets * 0.2**이다.
	
 3. 위의 두 시스템 콜을  호출하지  않은  프로세스들
	
	 - 각 프로세스들이 **(total_tickets - (1,2에서 할당한 ticket수) )/ 3의 프로세스 수** 만큼씩 ticket을 받는다.

### ticket - > stride 변환
ticket수와 stride 크기는 반비례하므로
**stride 크기 = some_large_value / ticket 수**
some_large_value는 implementation detail 명세가 나오면 결정하도록 하겠다.

<br>

## Actual Implementation of Stride Scheduler
기존에 존재하던 proc 구조체에 stride라는 필드를 추가하자.

### cpu_share, MLFQ_run() 시스템  콜을  모두  호출하지  않은  프로세스들

이  프로세스들의  경우  stride 크기가  같고, 사실상  round robin 방식으로  돌아가기  때문에  어떤  상태에서도  두  종류의  pass  값만  존재할  것이며  최대  pass - 최소  pass <= 1 * stride 일  것이다. 그렇기  때문에  두  개의  queue만  사용해서  많은  메모리를  사용하지  않고도  최소  pass 탐색  시간을  크게  줄일  수  있을  것이라  판단했다.

#### 필요한 변수들

min_queue: 최소 pass 값을  가지는  프로세스들의 proc 구조체를 포함하는 queue

max_queue: 최대  pass  값을  가지는  프로세스의  proc 구조체를  포함하는 queue

최소  pass 값을  저장할  변수(초기값은 0) min_pass_val

stride 크기를  저장할  변수 size_of_stride

이  부분은  다음과  같은  규칙으로  실행된다.

1.  Queue0안에  있는  프로세스의  pass = min_pass_val, Queue1  안에  있는  프로세스의  pass = min_pass_val + size_of_stride
2.  처음  실행된  프로세서  혹은  blocking 되어있다가  runnable이  된  프로세서는 Queue0에  들어간다.
3.  Queue0에서  1 tick  실행된  프로세스는  Queue1 으로  이동한다.
4.  Queue0의  모든  프로세스들이  실행되어  Queue0가  비게  되면 Queue1이  Queue0가  되고  Queue0는  빈  상태가  되고, min_pass_val값을  1 * size_of_stride만큼  증가시킨다. (Queue0, Queue1이  모두  비게  되면  아무것도  하지  않는다.)

### Cpu_share 시스템  콜을  호출한  프로세스들

x%를  요구했다고  한다면  ticket 수 = (총  티켓  수) * x / 100

#### 필요한 변수들

Stride 크기를  저장할  변수  size_of_stride

Pass 값을  저장할  변수  pass_val

1 tick 실행될  때마다  pass_val += size_of_stride

<br>

## Actual Implemenation of MLFQ Algorithm
Basically follow the rules in the book

- Rule 1 : If Priority(A) > Priority(B), A runs (B doesn’t).
- Rule 2 : If Priority(A) = Priority(B), A & B run in RR.
-  Rule 3 : When a job enters the system, it is placed at the highest priority.
- Rule 4 : Once a job uses up its time allotment at a given level (regardless of how many times it has given up the CPU), its priority is reduced(i.e., it moves down on queue).
- Rule 5 : After some time period S, move all the jobs in the system to the topmost queue.

### Multi Level Queues

allot_time[3] // stores the allotment time of Queue0, 1, 2 
time_quantum[3] // stores the time quantum of Queue0, 1, 2

Queue0, Queue1, Queue2 (Queue0 is the highest level queue), Blocked_processes (queue for storing blocked processes)
will be implemented using **linked list**

each node in the linked list has a pointer address to the proc struct data

added the variable named MLFQ_exec_t in existing proc struct for storing the value of execution time in current level queue.

#### Scenario
1-1. If there's a process that did not execute for the time quantum before, then execute it first. This variables may have been assigned in the stage 3.4.
> if proc_to_exec_first !=NULL
> >execute proc_to_exec_first for remaining_time
>
>proc_to_exec_first = NULL
>remaining_time = 0

go to the stage 2
 
1-2. Choose the first process in the highest priority process that is in runnable state and execute the process

> while(proc -> state != runnable) 	
>>proc  = proc -> next 
> 
> execute the proc

2. For every tick, save the time this process has been executed for.
> exec_t += 1

3-1. if the process is terminated, then remove it from the queue. And go back to stage 1

> if the process is terminated 
>> cur_queue.remove(proc)

3-2 . If the process is blocked, then go to stage 4
3-3 . if the quantum time has passed and it is still runnable, then go to stage 4
3-4.  If The process is still runnable but, the alloted time for MLFQ scheduler ends, then save the execution time so far and execute this process again when the MLFQ scheduler will get the chance. 
>proc_to_exec_first = executed_proc
>remaining_time = quantum time of the queue - execution time

update the execution time.
>executes_proc->MLFQ_exec_t+= execution time

update the unexecuted time.
>for process in all processes:
>>process->MLFQ_unexec_t+=execution time

MLFQ scheduler stops here until stride scheduler gives a chance to it.

4. Update the executed time and unexecuted time of processes
And if condition for going up or down is satisfied, then take action for that.

#### executed time check
update executed time and check whether it should go down
> executed_proc->MLFQ_exec_t += exec_t

if execution time of the process is greator than or equal to the allotment time of the queue, then move it to the back of the lower queue.
> if executed_proc->MLFQ_exec_t >= allot_t of that queue
>> cur_queue.remove(executed_proc)) lower_level_queue.push_back(executed_proc)

if not, then move it to the back of current queue.
>else
>> queue.push_back(cur_queue)
>>executed_proc->MLFQ_exec_t = 0

initialize the executed time
>exec_t = 0
>executed_proc->exec_t = 0

#### unexecuted time check
If any process is not executed right before and is greater than or equal to time for going up, then move all the processes to the highest prioirty queue in the following order.
processes originally in Queue2 - processes originally in Queue1 - processes originally in Queue0
original orders in the same queue should remain same.
>for queue in queues:
>> for process in queue:
>>> if process != executed_proc and process->state == "runnable"
>>>> process->MLFQ_unexec_t += exec_t
	>>>>> if processs->MLFQ_unexec_t >= some_time
	>>>>>>tmp = Queue[0]->next
	Queue[0].header->next = Queue[2].header->next  
	Queue[2]->next = NULL
	Queue[0].tail -> next = Queue[1]->next
	Queue[1]->next = NULL
	Queue[0].tail -> next = tmp

And initialize the unexecuted time.
> for process in Queue[0]
> >process->MLFQ_unexec_t = 0

go back to the stage 1.

