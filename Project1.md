# Simple User-level Unix shell

## 전반적인 구성
이 프로그램은 크게 세가지 부분으로 이루어져 있다.
1. user input또는 파일을 읽어오는부분
1. 1에서 받아온 값을 parsing해서 command 와 arguments 단위로 분리하는 작업
1. 주어진 command와 argument들로 프로세스를 실행하는 작업

## Part1
user input을 받는 부분은 main 함수에서 구현했다. argc의 값에 따라 interactive mode인지 batch mode인지 구별하도록 했으며, argc가 2보다 큰 경우에는 에러 메시지를 출력하도록 했다.

### 1 interactive mode
user input을 받을 char[4096] tmp를 선언했다. 4096이상의 입력이 들어오면 에러 메세지를 출력하도록 한다. 
한 줄을 받을때마다 parsing작업과 fork & exec 작업을 하고 작업이 끝나면 다음 입력을 기다린다. 

### 2. Bash mode
인자로 받은 파일을 열어 한줄씩 읽어온다. 한 줄을 읽어올 때마다 parsing 작업 및 fork & exec 작업을 하고 작업이 끝나면 파일의 다음 줄을 읽는 방식으로 계속한다.
이렇게 tmp 변수에 user input 혹은 파일의 한 줄을 담고 난 후 main함수에서는 ParseCommand함수를 호출한다.

## Part2.
ParseCommand 함수에서는 인자로 받은 문자열 변수에 대해 parsing 작업을 수행한다. 이 함수의 목적은 문자열 안에 있는 command들과 argument들을 unistd.h의 execvp함수가 인자로 받아 실행할 수 있는 형태로 재가공하는것이다. 
그 포맷은 다음과 같다. Command들을 C1, C2라 하고 C1에 대한 argument를 A11, A12. C2의 argument를 A21이라 하면 만들고자 하는 char*배열은 다음과 같다.

| element 0 | element 1 | element 2 | element 3 | element 4 | element 5 | element 6 |
| :---------: | :---------: | :----------: | :----------: | :----------: | :----------: | :----------: |
| C1 | A11 | A12 | NULL | C2 | A21 | NULL

이런 포맷으로 가공하는 이유는 execvp의 인자로 쉽기 넣어주기 위함이다.
execvp의 인자는 다음과 같다
첫번째 argument: command를 담고있는 char배열
두번째 argument: 첫번째 원소로 command, 두번째 원소부터는 argument를 포함하고 마지막 argument 다음 원소는 NULL이어야 한다.

특정 문자를 기준으로 문자열을 나누는 작업을 위해 strtok함수를 사용했다. 이 함수의 중요한 특징으로는 
1. 함수 호출 시 원본 문자열을 변형시킨다.
2. 함수 자체의 static 변수에 parsing하고있는 정보를 저장하기 때문에 한 번에 하나의 문자열에 대해서만 작업이 가능하다.
가 있었다.

command와 argument개수에 제한이 없기 때문에동적할당을 이용해야 했다. 여기서 고려한 방식은 두가지였다.
1. user input을 받을 때와 마찬가지로 처음 고정 크기를 정해 할당한 뒤, 그 크기를 넘어설 때마다 크기를 늘려 재할당하는 방식
2. 사전에 인자로 받은 string을 iterating하면서 command와 argument 개수를 파악하여 그 수만큼 동적할당 하는 방식

1번방식의 장점은 파싱작업 전에 불필요하게 중복되는 iteration과정을 거치지 않아도 된다는 점이며 단점은 command와 argument 개수가 많으면 많을수록 재할당을 자주 해야하고, 재할당 횟수를 줄이기 위해 증가 비율을 늘리면 많은 양의 메모리가 낭비될 수 있다는 점이다.
2번방식의 장점은 동적할당으로 할당받은 메모리를 남김없이 모두 사용한다는 것이며, 단점은 parsing작업에서도 하게 될 문자열 전체 iteration을 중복해서 하게 된다는 점이고, 이 cost는 문자열이 길어질수록 증가한다.

전체 문자열 iteration보다는 realloc의 호출로 인한 overhead가 더 크다고 판단했고 낭비되는 메모리 또한 줄일 수 있다는 점에서 2번방식을 선택했다.

Parsing에는 strtok 함수를 이용하며, 두 단계를 거친다.
1. 세미콜론(;)을 기준으로 한번 파싱하여 나온 command덩어리들을 순차적으로 commands 배열에 넣는다.
2. commands 배열에서 처음부터 순서대로 command 덩어리들을 꺼내 공백문자를 기준으로 parsing한다.

그리고 이렇게 parsing해서 나온 command와 argument들을 commands_and_arguments에 규칙에 맞게 넣는다. 이 규칙은 Part2 시작부분에 자세히 설명되어있다.
이렇게 만들어진 commands_and_arguments 배열은 전역변수에 저장되고 Part3의 ForkAndExec 함수가 사용한다.

## Part3
Part3에서는 ForkAndExec함수가 처리하기 쉬운 형태로 가공된 데이터를 받아 해당하는 command와 argument들로 프로세스를 실행시킨다.

commands_index 배열 안의 값들을 차례대로 읽어나가면서 command_and_arguments 안의 command가 시작되는 index를 알 수 있고, 이것을 이용하면 execvp함수에 필요한 인자를 쉽게 만들어낼 수 있다.
Fork로 command의 개수만큼 자식 프로세스를 만들고, 각 자식 프로세스에 실행할 command를 할당해서 실행하도록 하고 실행이 끝나면 종료하도록 한다. 부모 프로세스의 ForkAndExec함수는 모든 자식 프로세스가 끝날때까지 기다렸다가 return한다. 