# Light-weight Process
scheduling을 구현한 xv6 운영체제에 LWP 즉 thread를 구현한다.

<br>
<hr>
## 0. Design
구현 하면서 생각한 대로 안되던 부분에대한 생각

### 0.1. virtual memory
처음에 xv6의 가상 메모리가 어떻게 되는지 봤더니 쓰레드가 없다고 가정하고 프로그래밍 되어 있어서 처음 프로세스를 실행 할 시에 하나의 주솟값에서부터 아래로는 스택으로 사용하고 위로는 힙으로 사용하고있었다. 그런데 그러면 스택을 생성하기가 너무 어려운것 같아서 스택의 주소를 아예 위쪽으로 바꿔서 시작점이 다르게 하였고, 스택은 생성시에 맨 위에서부터 1페이지씩 생성하였다.

### 0.2 thread exit
exit가 호출되면 같은 pgdir 을 공유하는 모든 쓰레드를 그냥 죽여야지라고 생각했는데, allocproc만 호출하고 아직 쓰레드라고 할당도 안해준 상태로 switch가 된 뒤에 다른 쓰레드에서 종료시켜버리면 EMBRYO만 남는 사태가 벌어져서, 쓰레드를 죽이는 부분은 락을 잡고 무조건 처음 dealloc하는 쓰레드가 접근 했을 시에만 처리 해주었다.

### 0.3 wait
쓰레드가 여러번 fork하는데 모두 parent가 같아서 깨우면 안되는 걸 깨우는 부분이 있어서 그부분을 수정하였다. pipe와 fork 때문에 처리해야 했다.

### 0.4 exit
실제로 exit된 프로세스는 parent를 깨워야 하고 thread_exit된 프로세스는 main_thread를 깨워야 하는데 wait에서 거길 깨우려고 한게 아닌데 이상하게 깨워지는 사태가 벌어져서. 실제로 exit된 프로세스에게는 exit guard 를 하나씩 붙여줘서 체크하였다.

<br>
<hr>
## 1. How to Run

```c
$ cd ./xv6-public/; make clean; make; make CPUS=1 qemu-nox

$ ./threadtest
```
<br>
<hr>
## 2. OverView
proc struct에 새로 추가된 arguments와 `thread_create`, `thread_join`, `thread_exit`에 관한 설명
<hr>
## 2.1  `proc`
```c
// Per-process state
struct proc {
  // basic proc structre
  // add scheduling
  int tid;                     // [thread] thread id / init : -1
  int heap;                    // [thread] top of heap (main thread)
  int stack;                   // [thread] per process base_stack
  int hasThread[64];           // [thread] find empty stack space;
  struct proc *main_thread;    // [thread] main thread parent
  int maxtid;                  // [thread] stack max low;
  int alltickets;              // [thread] all thread's ticket saved a tmainthread
};
```
### 2.1.1 tid
**tid == 0** 인 process 는 처음 thread_create를 호출한 main_thread를 의미하고, **tid > 0** 인 process 는 main thread에서 부터 tid * PGSIZE만큼 떨어진 곳의 stack 을 사용하는 process이다.

### 2.1.2 heap
pgdir 을 공유하는 모든 thread가 함께 사용하는 heap의 주소이다.

### 2.1.3 stack
각 쓰레드별로 사용하는 유저스택의 가장 아래를 가리키고 있으며, 스택 copy나 clean을 위해 사용한다.

### 2.1.4 hasThread
프로세스 테이블의 max 프로세스 갯수인 64만큼으로 제한을 잡았고, 현재 main_thread가 index번째 쓰레드를 가지고 있는지 값을 가진다.

### 2.1.5 main_thread
main_thread가 자기 자신을 가리키고 있으면 그 자체로 메인 쓰레드이고, 다른 쓰레드는 자신을 호출한 쓰레드중 메인으로 하나를 정해서 포인터를 보유하고 있다.

### 2.1.6 maxtid
쓰레드를 생성시, 스택을 지울때 가장 아래있는 스택에서부터 위로 지우기 때문에 max값을 main_thread에 저장한다.

### 2.1.7 alltickets
cpu에서 tickets를 share 할 때 메인 쓰레드가 전체 티켓을 보관한다.
<hr>
## 2.1 `thread_create()`
kernel 수준의 thread를 만들기 때문에 process를 하나 새로 생성한다. 새로 생성한 프로세스의 main_thread를 호출한 thread로 만들어주고, thread가 stride라면 tickets을 share해준다. main_thread의 file descriptor를 복사해준다. main_thread에서 hasThread에 tid를 맞춰 할당한다.
새로 생성한 thread에게 stack공간을 새로 잡아주고 sp를 새로 할당한 stack에 넣어주고 시작지점을 start_routine에 넣어주고 state를 RUNNABLE로 수정한다.
![thread_create](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/thread_create.png)

## 2.2 `thread_exit()`
현재 쓰레드의 main_thread가 내 프로세스인지 확인하고 내 프로세스가 main_thread라면 그냥 `exit()`를 호출한다. 아닐 시에 join에서 필요한 값을 main_thread에선 사용하지 않는 maxtid에 저장하고, stride라면 stride queue에서 제거하고, tickets를 남은 thread에게 share한다. 그리고 상태를 좀비로 만들고 다른 쓰레드를 깨우고 다른 프로세스로 switch한뒤, join을 기다린다.
![thread_exit](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/thread_exit.png)

## 2.3 `thread_join()`
ptable을 순회하면서 내가 찾는 쓰레드가 있는지 찾는다. 없으면 return -1로 실패, 있다면 찾는 쓰레드가 종료되었는지 (state가 ZOMBIE) 확인한다. 만약 **ZOMBIE라면** exit에서 maxtid에 저장한 값을 return 값으로 저장하고, zombie 쓰레드를 초기화해준다 (UNUSED, kfree). 만약 **ZOMBIE가 아니라면** 아직 끝나지 않은 상태이므로, sleep을 하고있는다. exit에서 다른 쓰레드를 깨울 때 깨어날 것이다.
![thread_join](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/thread_join.png)

<br>
<hr>
## 3 Implement
LWP를 구현하기 위해서 수정한 함수들 설명

### 3.1 `growproc()`
process 의 heap을 공유하기 때문에 하나의 process 의 sz가 아닌, main_thread의 heap 을 늘리거나 줄이고, heap 값을 return 하도록 수정
![growproc](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/growproc.png)

### 3.2 `fork()`
기존에 사용하던 stack을 main_thread의 stack으로 설정하고 userstack을 그 아래부터 새로 쌓는다.
![fork](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/fork.png)

### 3.3 `exit()`
프로세스가 종료되면 pgdir을 공유하는 모든 쓰레드가 함께 exit되도록 수정. dealloc thread를 활용한다.
![exit](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/exit.png)

### 3.4 `wait()`
내가 메인쓰레드가 아닌데, 나와 내 부모 모두 좀비라면 process를 죽인다. fork와 thread가 중첩으로 쌓일 때 예외처리
```c
for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
  if (p->pgdir == curproc->pgdir && 
          p->main_thread != p &&
          p->state == ZOMBIE &&
          p->parent->state == ZOMBIE){
    kfree(p->kstack);
    p->kstack = 0;
    p->pid = 0;
    p->parent = 0;
    p->name[0] = 0;
    p->killed = 0;
    p->state = UNUSED;
  }
}
```

### 3.5 `share_tickets()`
쓰레드가 생성되거나 지워질 때 tickets를 나눠가진다. 이전 스케줄러에서 구현한 `set_cpu_share`가 호출 될때도 역시 호출되며, pgdir이 같은 thread를 찾아 tickets을 나눈다.
```c
  for (p = ptable.proc; p < &ptable.proc[NPROC]; p++)
  {
    if (p->main_thread == mthread)
    {
      p->u2.tickets = cnt;
      p->u3.stride = STRIDE / cnt;
      if (p->type == 'm')
      {
        // new process
        p->type = 's';
        p->u1.passvalue = mthread->u1.passvalue;
        push(p);
      }
    }
  }
```

### 3.6 `deallocthread()`
쓰레드가 가지고있는 모든 쓰레드(`exitproc` 사용)를 지우고, 스택을 초기화한다.

### 3.7 `exitproc()`
proc을 초기화한다.

<br>
<hr>
## 4 RESULT
테스트에서 얻어낸 결과를 설명

### 4.1 `racingtest`
공유자원에 여러 쓰레드가 lock없이 접근해서 update를 하게되면, 원하는 결과를 얻지 못할 경우가 생긴다 (race condition).

### 4.2 `basictest`
각각의 생성된 쓰레드가 잘 진행하는지 확인한다. 5번 print를 찍고나서 받은 변수 + 1 한 것을 join으로 확인하였다. 

### 4.3 `jointest1,2`
thread에 변수값을 넣어주고, 잠시 기다렸다가 join을 하는데, join 하는 thread가 언제끝나던지 exit시에 zombie상태로 리턴값을 저장하고 있다가 join에 넣어주면서 thread를 clear하기 때문에 값이 보존된다.

### 4.4 `stresstest`
하나의 프로세스에서 쓰레드를 10개씩 생성했다, 지웠다를 35000번 반복한다. 메모리에서 릭이 나지 않는지 결과를 확인하였다.

### 4.5 `exittest1`
하나의 프로세스에서 여러 쓰레드를 호출하고 자기 자신이 return 되었을 때 모든 자식 thread를 모두 죽이는 지 확인하였다.

### 4.6 `exittest2`
하나의 프로세스에서 여러 쓰레드를 호출하고 자식 thread에서 exit을 호출 하였을 때, 메인쓰레드를 포함하여 모든 쓰레드를 죽이는지 확인하였다.

### 4.7 `exectest`
`thread_create`로 생성된 쓰레드에서 exec를 하였을 때 pgdir 을 공유하는 모든 프로세스를 죽이고 exec의 결과가 잘 나오는지 확인하였다.

### 4.8 `sbrktest`
수정된 growproc에서 heap이 잘 변하는지 확인하였다.

### 4.9 `killtest`
kill 신호가 갔을 시에, kill에 값을 넣어 두고 있다가 exit을 처리하는데 `exit()`과 같이 처리하는지 확인하였다.

### 4.10 `pipetest`
thread에서 fork를 하였을 때 file descriptor 가 제대로 복사되어 서로 통신이 가능한지 확인하였다.

### 4.11 `sleeptest`
thread중 하나가 `exit()`이 되었을 때, sleep중인 thread까지도 잘 죽이는지 확인하였다.

### 4.12 `stridetest1, 2`
`share_tickets`를 활용해서 쓰레드와 관련된 명령이 들어올 시에 티켓을 나눠주었다.

**forktest  추가하였습니다.**
![result1](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/result1.png)
![result2](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/result2.png)
![result3](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/result3.png)

<br>
<hr>
## 5 뒷풀이
아니 인간적으로 멀티쓰레드 돌리는데 쓰레드중 하나 종료되서 다 종료하고 있는데 그중에 하나가 allocproc만 해놓고 아무것도 설정 안해놓은채로 종료대버려서 embryo로 남아버려서 테스트를 5번정도 돌리면 그중에 한번 터지는걸 찾는건 너무 어려웠다. 심지어 찾았는데 어떻게 해결할지도 너무어려웠다.
고민의 흔적
![think]
(https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/think.jpeg)

암튼 잘 해결되서 기분이 좋다 ㅎ

그리고 대망의 20번 연속 test 돌리기 성공
![result4](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj3/result4.png)

