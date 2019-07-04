# Implementation Details
## Data Structure
#### proc 구조체 
추가적인 정보를 담기 위해 proc 구조체에 새로운 필드를 추가하고 새로운 enum type을 추가했다.

    enum schedulingmode {DEFAULT, FIXEDSHARE, MLFQ};`
    struct  proc {
        .
        .
        .
        .
        
	    enum schedulingmode schedmode; //Scheduling mode
        
	    double path; // striding path of the process
        
	    int fixedshare; // fixed share of the process, used only if called cpu_share
	        
	    struct  mlfqnode* mnode; // pointer to mlfqnode, used only if the process calls run_MLFQ
	    
	    int pathlevel;
    };

`schedmode`는 말 그대로 이 프로세스가 어떤 scheduling 방식에 의해 돌아가는지를 의미하며
`path`는 stride로 이동한 path
`fixedshare`는 fixedshare 프로세스일 경우에만 값을 가지며, 값은 고정된 %이다. proc 구조체에 stride 값을 저장해야 하는 프로세스는 fixed share 프로세스들 밖에 없기 때문에, stride 값 대신 fixedshare 값만 저장해도 된다.
`mnode`는 mlfq 프로세스일 경우에만 사용되는데 mlfq scheduling에 사용되는 링크드 리스트에 들어있는 자신의 mlfq node를 나타낸다.
`pathlevel`은 defaultvmp가 default 프로세스를 선택할 때 사용하는 값이다.

#### vmp 구조체
default 프로세스들을 대표하는 default vmp 의 정보를 담기위한 구조체

    struct
    
    {
    
	    double stride, path;
    
	    struct proc* highpr;
    
    } defaultvmp;


mlfq 프로세스들을 대표하는 mlfq vmp의 정보를 담기위한 구조체

    struct

    {
    
    	double stride, path;
    
    	struct mlfqnode* highpr;
    
    	int slice_cnt, tick_cnt;
    
    	int allottime[3], slice[3];
    
    } mlfqvmp;

여기서 `stride`, `path` 값은 vmp의 path와 stride를 가리키며,
`highpr`은 해당 vmp가 대표하는 프로세스 집단에서 실행 우선순위가 가장 높은 프로세스를 의미한다.

추가로 `mlfqvmp`에서 `slice_cnt`는 개별 프로세스의 연속적인 실행 시간을 측정하기 위함이고, `tick_cnt`는 priority boosting을 위한 전체 실행 시간을 측정하기 위한 변수이다.

#### MLFQ node 구조체 

MLFQ에서 각 프로세스를 abstraction하기 위한 node 구조체, 기본적으로 doubly linked list의 형태이다.

    struct  mlfqnode
    
    {
    
	    struct  mlfqnode* prev, *next;
    
	    struct  proc* self;
     
	    int state; //0: unused, 1: used, -1: header
    
	    int level; 
    
	    int exec_time; //executed time on this level
    
    };
`prev`, `next`는 각각 앞, 뒤의 node에 대한 포인터이고, `self`는 이 node가 나타내는 프로세스의 proc 구조체의 포인터. `level`은 현재 MLFQ level, `exec_time`은 현재 레벨에서의 총 실행 시간이다.



### MLFQ Scheduling 관련 함수

####  void initmlfq()

MLFQ를 initialize하는 데 사용되는 함수이다.

    void
    
    initmlfq()
    
    {
    
	    int i;
    
	    if(!mlfqheaders[0]){
    
	    for(i=0; i<4; i++){
    
		    mlfqheaders[i] =  &mlfqnodeslabs[NPROC + i];
    
		    mlfqheaders[i]->state  =  -1;
    
	    }
    
      
    
	    for(i=0; i<4; i++){
    
		    if(i!=3)
    
			    mlfqheaders[i]->next  = mlfqheaders[i+1];
    
		    if(i!=0)
    
			    mlfqheaders[i]->prev  = mlfqheaders[i-1];
    
	    }
    
      
    
	    mlfqvmp.slice[0] =  1;
    
	    mlfqvmp.slice[1] =  2;
    
	    mlfqvmp.slice[2] =  4;
    
	    mlfqvmp.allottime[0] =  5;
	    
	    mlfqvmp.allottime[1] =  10;
	    
	    mlfqvmp.allottime[2] =  10000;
	    
	    mlfqvmp.path  =  getminpath();
	    
	    mlfqvmp.stride  =  5;
	    
	    mlfqvmp.slice_cnt  =  0;
	    
	    mlfqvmp.highpr  =  0;
    
	    }
    
    }

MLFQ에 필요한 링크드리스트 헤더들을 생성하고, `mlfqvmp`의 field들을 초기화해준다. `mlfqvmp.path`는 그 당시의 최소 path값으로 초기화를 해준다.

#### lowerlevel(struct mlfqnode*)

인자로 받은 mlfqnode를 한 단계 낮은 level의 queue의 가장 뒤로 이동시키는 함수

    void
    
    lowerlevel(struct mlfqnode* m)
    
    {
    
	    if(m->level  ==  2)
    
		    return;
    
	    remove(m);
    
	    insertBefore(mlfqheaders[m->level  +  2],m);
    
	    m->level+=1;
    
    }

#### priorityboost()

MLFQ의 모든 node들을 최상위 level로 올리는 함수이다. 올리는 순서는 그대로 유지한다.

    void
    
    priorityboost()
    
    {
    
	    struct mlfqnode* m;
    
	    if(mlfqheaders[0]){
    
		    int i;
    
		    for(i=2; i>0; i--){
    
			    remove(mlfqheaders[i]);
    
			    insertBefore(mlfqheaders[i+1], mlfqheaders[i]);
    
		    }
    
		    m = mlfqheaders[0];
    
		    while(m){
    
			    if(m->state  ==  1  && m->level!=  1){
    
				    m->level  =  0;
    
				    m->exec_time  =  0;
    
			    }
    
		    m = m->next;
    
		    }
    
	    }
    
    }

필요한 값 초기화 작업들도 해준다.

#### updatevals()
ptable.proc 배열을 순회하면서 defaultvmp와 mlfqvmp의 값들을 업데이트하는 함수.

    void
    
    updatevals()
    
    {
    
	    struct proc* p =  0;
	    
	    double min =  -1;
	    
	    double min2 =  -1;
	    
	    int totalfixedshare =  0;
	    
	    defaultvmp.highpr  =  0;
	    
	    fixedmin =  0;
	    
	    int mlfqcnt =  0;
    
	    for(p = ptable.proc; p <  &ptable.proc[NPROC]; p++){
    
		    if(p->state  == RUNNABLE){
    
		    if(p->schedmode  == DEFAULT){
    
		    if(min2 ==  -1  || p->path< min2)
    
		    {
    
			    min2 = p->path;
    
			    defaultvmp.highpr  = p;
    
		    }
    
	    }
    
	    else  if(p->schedmode  == FIXEDSHARE){
    
		    totalfixedshare += p->fixedshare;
    
		    if(min ==  -1  || p->path  < min){
    
			    fixedmin = p;
    
			    min = p->path;
    
		    }
    
	    }
    
	    else
	    {
    
		    mlfqcnt++;
	     }
    
	    }
    
    }
    
    if(defaultvmp.highpr){
    
	    defaultvmp.highpr->path  = defaultvmp.path;
    
    }
    
    if(mlfqcnt){
    
	    defaultvmp.stride  = (double)100  / (double)(80  - totalfixedshare);
    
    }
    
    else{
    
	    defaultvmp.stride  = (double)100  / (double)(100  - totalfixedshare);
    
    }
    
    mlfqvmp.highpr  =  choosebymlfq();
    
    }

이 함수는 ptable.proc을 돌면서 모든 proc 구조체를 체크해 default process, fixed share process, mlfq process들 각각에 대해 우선순위가 가장 높은 프로세스를 결정하고 업데이트한다.

#### choosebymlfq

    struct mlfqnode*
    
    choosebymlfq(){
    
	    if(mlfqheaders[0] ==  0)
    
		    return  0;
    
	    struct mlfqnode* m = mlfqheaders[0];
    
	    struct mlfqnode* tmp =  0;
    
	    if(mlfqvmp.highpr  && mlfqvmp.highpr->self->state  == RUNNABLE)
    
		    return mlfqvmp.highpr;
    
	    while(m){
    
		    if(m->state  !=  1){
    
			    m = m->next;
    
			    continue;
    
		    }
    
		    if(m->self->state  != RUNNABLE && m->self->state  != SLEEPING){
    
			    tmp = m;
    
			    m = m->next;
    
			    delete(tmp);
    
			    continue;
    
		    }
    
		    if(m->self->state  == RUNNABLE)
    
			    break;
    
		    m = m->next;
    
	    }
    
	    if(!mlfqheaders[0]->next)
    
	    mlfqheaders[0] =  0;
    
	    return m;
    
    }

MLFQ scheduling 방식으로 가장 우선순위가 높은 RUNNABLE 프로세스를 찾아 return 하는 함수. MLFQ linked list를 앞에서부터 traverse하면서 RUNNABLE한 node를 찾으면 return 한다. 

#### choosebystride

    struct proc*
    
    choosebystride(){
    
	    updatevals();
    
	    if(defaultvmp.highpr)
    
		    defaultvmp.highpr->path  = defaultvmp.path;
    
	    if(mlfqvmp.highpr){
    
		    mlfqvmp.highpr->self->path  = mlfqvmp.path;
    
		    return  getminproc(fixedmin, getminproc(mlfqvmp.highpr->self, defaultvmp.highpr));
    
	    }
    
	    else{
    
		    return  getminproc(fixedmin, defaultvmp.highpr);
    
	    }
    
    }

strdiing scheduling 방식으로 가장 우선순위가 높은 프로세스 (path가 가장 작은 프로세스) 를 선택하여 return하는 함수. updatevals를 호출하여 각 프로세스 집단의 highest-prioriy 프로세스를 업데이트 한 뒤 그들 중 highest priority 프로세스를 path 비교를 통해 결정하고 return 한다.

#### scheduler

    void
    
    scheduler(void)
    
    {
    
	    struct proc *p;
    
	    struct cpu *c =  mycpu();
    
	    c->proc  =  0;
    
	    for(;;){
    
		    // Enable interrupts on this processor.
    
		    sti();
    
      
    
		    // Loop over process table looking for process to run.
    
		    acquire(&ptable.lock);
    
		    while((p =  choosebystride()) !=0){
    
			    if(p->state  != RUNNABLE)
    
				    continue;
    
			    if(p->schedmode  == DEFAULT){
    
				    defaultvmp.path  += defaultvmp.stride;
    
    p->path+=1;
    
			    }
    
			    else  if(p->schedmode  ==FIXEDSHARE){
    
				    p->path  += (double)(100/(double)p->fixedshare);
    
			    }
    
			    else  if(p->schedmode  == MLFQ){
    
				    mlfqvmp.path+= mlfqvmp.stride;
    
				    mlfqvmp.slice_cnt++;
    
				    p->mnode->exec_time+=1;
    
				    mlfqvmp.tick_cnt++;
    
				    if(mlfqvmp.slice_cnt  >= mlfqvmp.slice[p->mnode->level] || p->state  != RUNNABLE){
    
					    if(p->mnode->exec_time  >= mlfqvmp.allottime[p->mnode->level]){
    
						    lowerlevel(p->mnode);
    
						    p->mnode->exec_time  =  0;
    
					    }
    
				    else{
    
					    remove(p->mnode);
    
					    insertBefore(mlfqheaders[p->mnode->level  +1], p->mnode);
    
				    }
    
				    mlfqvmp.slice_cnt  =  0;
    
				    mlfqvmp.highpr  =  0;
    
			    }
    
			    if(mlfqvmp.tick_cnt  ==  100){
    
				    mlfqvmp.tick_cnt  =  0;
    
				    priorityboost();
    
			    }
    
		    }
	    
		    // Switch to chosen process. It is the process's job
	    
		    // to release ptable.lock and then reacquire it
	    
		    // before jumping back to us.
	    
		    c->proc  = p;
	    
		    switchuvm(p);
	    
		    p->state  = RUNNING;
    
		    swtch(&(c->scheduler), p->context);
    
		    switchkvm();
    
      
    
		    // Process is done running for now.
    
		    // It should have changed its p->state before coming back.
    
		    c->proc  =  0;
    
	    }
    
	    release(&ptable.lock);
      
    
	    }
    
    }

Scheduler 함수는 계속해서 loop를 돌면서 choosebystride 함수를 호출해 highest-priority 프로세스를 찾고, 그 프로세스가 RUNNABLE하다면 실행시키고 그 프로세스의 scheduling mode에 따라 적절하게 data를 update해준다.

### System calls

#### cpu_share(int)
cpu_share는 우선 기존에 돌고있던 fixed share 프로세스들을 체크해서 현재 그들에게 할당된 총 cpu portion을 구해 호출한 프로세스가 원하는 만큼 할당이 가능한지 체크한 뒤, 가능하다면 콜을 호출한 프로세스가 요구한 만큼의 portion동안 실행되도록 scheduling mode를 바꿔준다.

   

    int
    
    cpu_share(int n)
    
    {
    
	    struct proc* p;
    
	    int totalfixedshare =  0;
    
	    acquire(&ptable.lock);
    
    
	    for(p = ptable.proc; p <  &ptable.proc[NPROC]; p++){
		    //add all the fixedshare
    
		    if(p->schedmode  == FIXEDSHARE && (p->state  == RUNNABLE || p->state  == SLEEPING))
    
			    totalfixedshare += p->fixedshare;
    
	    }
    
      
    
	    if(n <=  0  || totalfixedshare + n >  20){
	    // if portion exceeds 20%, then return -1
     
		    release(&ptable.lock);
    
		    return  -1;
    
	    }
    
	    p =  myproc();
    
	    p->schedmode  = FIXEDSHARE;
    
	    p->fixedshare  = n;
    
	    p->path  =  getminpath();
    
	    release(&ptable.lock);
    
	    return  0;
    
    }

#### run_MLFQ()

    int  run_MLFQ(){
    
	    struct mlfqnode* m;
    
	    if(!mlfqheaders[0])
    
		    initmlfq();
    
	    m =  allocmlfqnode(myproc());
    
	    myproc()->schedmode  = MLFQ;
    
	    insertafter(mlfqheaders[0], m);
    
	    return  0;

    }

MLFQ 구조가 초기화되지 않았다면 초기화를 해주고, 호출한 프로세스를 나타내는 새로운 MLFQ node를 만들어 MLFQ에 넣은 뒤, 프로세스의 scheduling mode를 바꾼다.

####  getlev

    int  getlev(){
    
    struct proc* p =  myproc();
    
    if(p->schedmode!=MLFQ)
    
    return  -1;
    
    return p->mnode->level;
    
    }
    
호출한 프로세스의 현재 MLFQ 에서의 level을 출력 (0~2)
호출한 프로세스가 MLFQ 프로세스가 아니라면 -1을 return