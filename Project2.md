# Design rational

### Terms
글을 읽기에 앞서 알아둬야할 용어들이 있다. 
- fixedshare 프로세스 :  cpu_share콜을 호출하여 정해진 portion of cpu를 할당받는 프로세스
- mlfq 프로세스: run_MLFQ 콜을 호출하여 MLFQ scheduling 방식으로 cpu share를 할당받는 프로세스
- default 프로세스: 위의 두 경우에 해당하지 않는 일반적인 프로세스

### overview

여러가지 scheduling 방식을 combine하여 실제로 구현하다보니 몇 가지 문제에 부딪쳤고, 그 때문에 milestone1에서 고안했던 디자인을 다소 수정했다. 

timer interrupt가 발생하고 scheduler가 호출되면, 어떤 경우에도 scheduler는 stride scheduling 방식에 의해 실행될 프로세스를 선택한다. 하지만 이 stride scheduling queue에는 default 프로세스와, MLFQ 프로세스는 각각 존재하는 것이 아니라 각 집단을 대표하는 가상의 프로세스만이 존재하고, stride scheduler가 만약 이런 가상의 프로세스를 선택하면 가상의 프로세스는 자신이 대표하는 집단 내의 우선순위가 가장 높은 프로세스에게 실행기회를 준다. 그림으로 나타내자면 다음과 같다.

![](https://lh3.googleusercontent.com/5twXF4gmfq1qV14IrseXjoYF5wR8Om6FeNthOTg50VcVz9ZAkFDz4mys1hqCOJzIqaW3tnGkDR_V "figure1")

이 방식에 대해서는 뒤에서 자세히 설명하도록 하고, 우선 왜 이런 방식을 택했는지에 대한 이유를 설명하겠다.

<br>

### Default Process path 조율 문제
Default process들에게 각각 stride와 path 값을 주고 연산을 하려다 보니 문제가 발생했다.
예를 들어, 다음과 같은 경우를 생각해보자.
##### stage1
![](https://lh3.googleusercontent.com/oWcctxpqisSkvGkCMlQ0lVAzZ2E2CKYmd9FCHErgnKCxOgDqAL4cZlzdgbq-dbxXcNp04He48YJd "figure2-1")

default1~5의 path값은 모두 같았고, 스케줄러가 다음 실행될 프로세스로 default1을 선택했다.


##### stage2 
![](https://lh3.googleusercontent.com/0ft1uv-nQsDsuWJU-2EVadMWT-QcIuGrWR9dZNttb4zddnzRCWazlultO2rU9aVN0dK_cbCnLVmU "figure2-2")

default1이 실행되고 난 뒤 stride 값만큼 path가 증가해 아래와 같은 상황이 되었다.


##### stage3
![](https://lh3.googleusercontent.com/LMyVa7JExuh404exUD1nBvUAi2yzXQu3DyHA-2AuaKu1ASC7kk_16zAMfNrsOWIrBxUm7LWPu0-0 "figure2-3")
그리고 그 다음에 실행기회를 받은 default2,3,4가 모두 실행 후 종료되었다고 하면, Default1과 Default5만 남게 되고, 프로세스 수가 줄었기 때문에 각각의 default 프로세스가 가지는 ticket 수는 늘어나고, stride 값은 줄었을 것이다.

##### stage4

![](https://lh3.googleusercontent.com/lWMjB6hDNXRSRs1P_MvKf8aF_XtocjuYTjP9bpCX4JlqW48KRcdFSmX4YXqd8Pq_Arvoa0VBlBMx "figure2-4")

default5의 path 값이 최소였기 때문에 default5가 실행된 모습이다, Stride 값이 작아졌기 때문에 실행 후에도 default1보다 path가 작다.

##### stage5
![](https://lh3.googleusercontent.com/D9NGoP5yMMHU1NqUZ_177w_lJWirB3EDGGiI5D7wGK62PWTQXIz4eGFnoGVpiYgFNPinZqzj5XfV "figure2-5")

바로 전에 default5가 실행되었음에도 불구하고 path가 더 작기 때문에 default5가 다시 실행된다.
분명 default1과 default5는 같은 default process이기 때문에  같은 cpu share를 점유해야 하고 Round Robin 방식으로 돌아야 한다. 하지만, 이 경우 default5가 default1보다 더 많은 cpu share를 점유하고 있다. 

### 해결 방안
이런 경우를 깔끔하게 해결하려면 프로세스 구성이 변경되었을 때 stride 값 뿐만 아니라 path 값도 조율이 필요하다. 하지만 그럴 때마다 path 값을 조율해주는 것은 고려해야 corner case들이 많고, overhead도 꽤나 크다고 생각해서 아래와 같은 방식을 고안하게 되었다.

### Virtual Manager Process
default 프로세스 각각에게 stride와 path를 부여하는 방식에서 벗어나, 모든 default 프로세스들을 대표할 수 있는 가상 프로세스를 만들자. stride scheduler는 default 프로세스 여러개가 있는 것이 아니라 이 프로세스 하나가 있다고 생각한다. 이 프로세스는 가상 프로세스로서 실제로 실행되는 것이 아니라, scheduling에서만 활용된다. 이 가상 프로세스를 virtual manager process, 줄여서 vmp라고 하자.
##### ticket, stride 설정 방식
이 vmp는 이 프로세스가 대표하는 프로세스들이 점유해야 하는 cpu share의 총 합 만큼을 점유하는 것처럼 동작한다.

>Default_vmp_tickets = 총 티켓 수 X  (100 - (fixed share process들에게 할당된 % + 20 (MLFQ 프로세스가 있다면))) / 100

### Default 프로세스 관리 방식
stride scheduler는 VMP가 단지 일반 프로세스인 것처럼 생각한다.
즉, VMP의 pass가 최소라면 실행 기회를 주고, 실행이 되면 VMP의 path 값을 VMP의 stride 만큼 증가시킨다.

여기서 다른 점은 VMP가 실행 기회를 받았을 때이다. VMP는 자신이 선택되면 자신이 대표하는 default 프로세스들 중 하나를 선택해서 그 프로세스에게 실행 기회를 준다. 이 때 프로세스를 선택하는 기준이 필요하다. 

### Pathlevel
Pathlevel은 VMP 내에서 default process가 사용하는 path 값이라고 보면 된다. 즉, 어떤 default process가 실행되었을 때 pathlevel이 1 증가하고, VMP는 실행 기회를 받았을 때 pathlevel이 가장 낮은 default process에 실행 기회를 준다.

### FixedShare 프로세스 관리 방식
FixedShare 프로세스는 다른 프로세스에 상관없이 일정한 양의 티켓을 가진다. N%의 cpu share를 점유하는 프로세스의 경우

> FIxed_share_ticket = 총 티켓 수 X (N / 100)

### MLFQ 프로세스 관리 방식
MLFQ 프로세스들의 경우 총 20%의 고정된 cpu share를 점유해야 하므로, 앞의 default 프로세스에서 사용한 VMP 방식을 사용한다. 
> MLFQ_vmp_tickets = 총 티켓 수 X 0.2

마찬가지로 stride scheduler가 MLFQ VMP에 실행 기회를 주면 MLFQ scheduling 방식에 의해 결정된 MLFQ 프로세스에게 실행 기회를 주는 방식이다. 

MLFQ의 실제 구현에는 수정이 빈번하게 일어나고, 큐의 다양한 지점에서 일어날 수 있다는 점을 고려해 Linked List를 이용해 구현했다.








# Scheduling Scenarios
### overview
이 스케쥴러에는 크게 두가지 stride scheduling pool이 있다.
main stride schdeuling poool에는 VMP들과 fixed share 프로세스들만 존재한다.
- fixed share 프로세스가 선택되면 그 프로세스가 실행 기회를 받고,
- default VMP가 실행 기회를 받으면 default VMP 내부의 sub stride scheduling pool에 있는 default 프로세스들 중 pathlevel이 최소인 프로세스에게 실행 기회를 준다.
- MLFQ VMP가 실행 기회를 받으면 MLFQ 안에 있는 프로세스들 중 highest priority 프로세스에게 그 실행 기회를 준다.

### 프로세스가 새로 시작될 때
프로세스가 새로 시작되면 항상 default 프로세스로 시작하기 때문에 sub stride scheduling pool로 들어가 default VMP의 관리를 받는다.

### 프로세스가 fork 되는 경우 
프로세스가 fork될 때 자식 프로세스가 부모 프로세스의 scheduling mode까지 그대로 복사를 해야 하나에 대한 고민이 있었지만, 만일 그대로 복사한다면 fixed share 프로세스인 경우에는 총 fixed cpu share가 20%를 넘을 수 있는 위험이 있기에 자식 프로세스는 생성될 때 부모의 scheduling mode에 관계없이 defualt 프로세스로 시작되는 것으로 구현했다.

### 프로세스가 sleeping 상태가 되는 경우
이 경우에 고민이 정말 많았다. Sleeping 상태에서 깨어날 때 path값을 조정해줘야 하냐는 것이었는데, 
- 만일 조정을 안해준다면 오랜시간 sleeping 후에 깨어난 프로세스의 path값은 매우 작아 계속해서 우선순위를 높게 유지하고 오랜 시간 수행이 될 것이다.
- 반대로, path값을 그 당시의 최소 path로 조정을 해준다면 오랜시간 sleeping 후 깨어난 경우에도 프로세스 간 cpu share 비율이 안정적으로 유지될 것이다. 하지만, 이를 악용하는 프로세스가 있을 수 있다. 엄청나게 짧은 간격으로 sleep과 wakeup을 반복하면 실행을 한 뒤 path가 증가했지만, sleep& wake up을 하면 다시 path가 최소값으로 맞춰지기 때문에 다시 우선순위를 차지할 수 있고, 이것은 starvation 문제를 일으킬 수 있다.
- 후자의 경우 악용될 시 starvation 문제가 발생할 수 있고, 이것이 전자의 문제보다 더 심각하다고 판단해 전자의 방식대로, wake up 시 path 조정을 따로 해주지 않기로 했다. 

### 프로세스가 종료될 때
- 종료된 프로세스가 default 프로세스일 때
sub stride scheduling pool에서 제외된다.

- 종료된 프로세스가 fixed share 프로세스일 때
main stride scheduling pool에 있는 프로세스들의 ticket이 재할당되고, 그것을 기반으로 stride가 재설정된다.

- 종료된 프로세스가 MLFQ 프로세스일 때
해당 프로세스는 MLFQ의 queue에서 삭제되고, 더이상 돌고있는 MLFQ 프로세스가 없다면 MLFQ VMP는 main stride scheduling pool에서 빠지고, main stride scheduling pool에 있는 프로세스들의 ticket이 재할당되고, 그것을 기반으로 stride가 재설정된다.

### 프로세스가 실행 기회를 받아 실행을 마쳤을 때
- default 프로세스인 경우
해당 프로세스의 pathlevel이 1 증가하고, default VMP의 path 값이 stride만큼 증가한다.
- fixed share 프로세스인 경우
해당 프로세스의 path가 stride만큼 증가
- MLFQ 프로세스인 경우
해당 level의 time slice를 채웠거나 RUNNABLE 상태가 아니라면 위치가 바뀌는데 allotment time을 채웠다면 하위 level의 queue로 내려가고 allotment counter, time slice counter를 초기화, 아니라면 같은 level의 맨뒤로 이동하고 time slice counter를 초기화
전체 tick counter를 +1 하는데, 만일 Priority Boosting frequency 만큼이 흘렀다면 priority boosting을 수행한다.

### Scheduling mode change
#### cpu_share를 호출하는 경우
프로세스는 이제 default VMP의 관리를 받지 않고, main stride scheduling pool에 독립적으로 존재하며, 요구한 portion에 맞게 stride값을 부여받고, path는 그 순간 main stride scheduling pool 에서 최소 path 값을 가진다. 이것은 과거의 실행 기록과 관계없이 요구한 cpu portion을 확실하게 보장해주기 위함이다.

이 경우 default_VMP의 stride 값이 재조정된다.

#### run_MLFQ를 호출한 경우
마찬가지로 default VMP의 관리에서 벗어나 MLFQ VMP의 관리를 받는다. 만일 돌고있었던 MLFQ 프로세스가 없었다면, MLFQ VMP가 새로 생성되어 stride = 5, path = main stride scheduling pool의 최소 path 값으로 설정된다.
MLFQ VMP가 main stride scheduling pool에서 실행 기회를 받으면, MLFQ scheduling alogrithm에 의해 highest priority 프로세스를 실행시킨다. 

### path값이 같을 때
우선순위: fixed share 프로세스들 > MLFQ VMP > default VMP 순서이다.
fixed share 프로세스들이 요구한 portion을 guarantee해주고자 가장 높은 우선순위를 주었고, MLFQ도 총 20%의 portion을 확보해야 하므로 그 다음 우선순위를 주었다.



# 테스트 결과 분석
테스트에는 piazza에 올라온 test_scheduler.c 파일을 조금씩 변형해가며 사용했다.

 - Test Environment
	- Ubuntu 16.04 LTS
	- gcc 8.3
	- qemu-nox (CPUS=1)
        - xv6

## Test Program 분석
Test Program은 다음과 같이 동작한다.
1. 부모 프로세스 하나가 실행
2. 부모 프로세스가 workload의 개수만큼 자식 프로세스를 만들고, 각 자식 프로세스에서는 workload에서 정한 option과 args에 따라 함수를 실행
3.  option의 종류
- 공통적인 부분
실행되자마자 uptime으로 시작 시간을 저장하고 for문을 돌면서 cnt값을 1씩 증가시키면서 계속 시간을 체크해서 lifetime이 다 되면 for loop를 탈출해서 cnt 값을 출력하고 종료한다.

함수와 옵션에 따른 행동
- 함수가 test_default인 경우
	- 일반적인 경우,  어떠한 scheduling system call도 호출하지 않는다.
-  함수가 test_stride인 경우
	- 인자로 받은 값으로 cpu_share를 호출
- 함수가 test_mlfq인 경우
	- 공통적인 부분
		- for loop에 들어가기 전에 run_MLFQ를 호출한다.
	- 옵션이 MLFQ_NONE인 경우
		- 가장 일반적인 경우, 달리 아무것도 하지 않는다.
	- 옵션이 MLFQ_YIELD인 경우
		- for loop 안에서 cnt를 하나 증가시키고 yield콜을 통해 cpu 점유를 포기한다.
	- 옵션이 MLFQ_LEVCNT인 경우
		- for loop 안에서 getlev함수를 호출해 당시의 MLFQ level 값을 저장하고, 끝나기 전에 cnt와 함께 각 MLFQ level count를 출력한다.
	- 옵션이 MLFQ_LEVCNT_YIELD인 경우
		- MLFQ_LEVCNT와 같지만 loop를 한번 돌때마다 yield콜을 호출해 cpu 점유를 포기한다.
		
## 결과 분석

### 테스트 프로그램 수정

아래와 같은 구성으로 테스트를 진행했다.
####  test_default, test_stride(5), test_stride(15), test_mlfq(MLFQ_LEVCNT), test_mlfq(MLFQ_NONE)

![enter image description here](https://lh3.googleusercontent.com/MM0VURE75F7dttcvP87mQKGPQRGI9YMzsxfUEqD2Wx_-awc9Z3Oa55JoDF8zMADAncgVVMUv_9V2 "Figure3-1")

결과가 예상과 크게 달랐다. 다른 프로세스들의 cnt 비율은 어느정도 맞았지만, MLFQ_LEVCNT의 cnt 크기가 너무 작았다. MLFQ_LEVCNT와 MLFQ_NONE의 cnt 합이 전체의 20%가 되어야 하고, 두 함수가 비슷한 cpu_share를 차지할 것이라 생각했는데 MLFQ_LEVCNT의 cnt 값이 예상치를 크게 밑돌았다.

MLFQ_LEVCNT에는 getlev를 호출하고 그 값을 저장하는 부분이 추가로 있었고, 이 부분의 실행 시간 때문에 1tick 동안 cnt++ 부분을 다른 프로세스들에 비해 많이 수행하지 못했다는 생각이 들었고, 레벨을 저장하는 부분을 주석 처리한 뒤 테스트를 다시 진행했다. 결과는 다음과 같았다. 

![](https://lh3.googleusercontent.com/18luuOCihSjV9N_olCUcu450J3Yinz5Dzp5GBurP_mw9lv8D5Q3kFiPcBVDSjRwXsLwJgqODxc3l "Figure3-2")

결과가 예상치에 근접하게 잘 나왔다.
실행 tick수의 비율을 정확히 파악하기 위해서는 수정이 필요할 것 같아 아래의 테스트에서는 모든 함수에서 cnt값을 증가시킨 뒤 yield하도록 코드를 고쳐 테스트를 진행했다. 

###  test_default x2 + test_stride(15%) + test_stride(5%) + test_mlfq(MLFQ_YIELD)  + test_mlfq(MLFQ_YIELD_LEVCNT)

![](https://lh3.googleusercontent.com/R49x6N-ydiEUgzkE0jslFj0hYG1mTsPm5p4gwTmQ-_tyniwrxVDJSZQMxEnUmOIDmbiGM0Sugfld "Figure3-3")

test_stride가 각각 요구한 만큼의 portion을 할당받고, MLFQ scheduling으로 돌아가는 프로세스들이 총 합쳐서 20%만큼을 차지해야하며, test_default 프로세스들을 (100 -20 -20) /2 = 30% 만큼의 시간동안 실행이 될 것이라 생각했다.


# Actual Implementation
[Implementation details](https://hconnect.hanyang.ac.kr/2019_ELE3021_13095/2019_ELE3021_2015004675/wikis/mlfq-and-stride-scheduler-milestone2-implementation-documentation)