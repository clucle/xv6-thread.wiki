# MLFQ and Stride scheduling
Make custom scheduling by using MLFQ and Stride scheduling. 

<br>
## 1. How to Run

```c
$ cd ./xv6-public/; make clean; make; make CPUS=1 qemu-nox

$ ./test_master
$ ./test_mlfq 0
$ ./test_mlfq 1
$ ./test stride n (0 < n <= 80)
```
<br>
## 2. Structure

### 2.1 `proc`

`proc` is struct for process. It additionaly have type, and variable used according to type

```c
// Per-process state
struct proc {
  // basic proc structre
  // ...

  // add variable for this shceduling
  char type;                   // default 'm' mlfq / call cpu share 's' stride
  union {
    int priority;              // [mlfq]   cur process priority
    int passvalue;             // [stride] cur process passvalue
  } u1;
  union {
    int tick;                  // [mlfq]   cur process tick
    int tickets;               // [stride] cur process tickets
  } u2;
  union {
    int runticks;              // [mlfq]   cur process runticks
    int stride;                // [stride] cur process stride
  } u3;
};
```

### 2.2 `mlfq`

`mlfq` is struct for mlfq scheduling.

```c
struct mlfq {
  int priority;                // priority of mlfq queue
  int passvalue;               // cur location (compare stride passvalue)
  int index;                   // index using round robin
  int tick;                    // mlfq tick for boost
};
```

### 2.3 `pqstride`

`pqstride` is struct for stride scheduling. It has min heap priority queue (compared by passvalue). Min passvalue process exists top of pq.

```c
struct pqstride {
  struct proc* p[NPROC + 1];   // process priority queue
  int cntproc;                 // count stride nodes
  int total_tickets;           // stride total tickets <= 80
};
```

### 2.4 `ptable`

`pqstride` is struct for all process. It has basic process, mlfq, stride.

```c
struct {
  struct spinlock lock;
  struct proc proc[NPROC];
  struct pqstride stride;
  struct mlfq mlfq;
} ptable;
```
<br>
## 3.Implement

### 3.1 MLFQ

![mlfq](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj2/1.png)

#### 3.1.1 `check_down_priority()`

When process run as much as time allotment, it's priority have to go low priority. `runlimit` return time allotment according to priority
```c
int
runlimit(int priority)
{
  if (priority == 0) return 5;
  if (priority == 1) return 10;
  panic("run limit get wrong priority");
  return -1;
}


void check_down_priority(struct proc* p) {
  if (p->u1.priority > 1) return ;
  if (p->u3.runticks >= runlimit(p->u1.priority)) {
#if DEBUG
    cprintf("PRIORITY DOWN\n");
#endif
    p->u1.priority++;
    p->u2.tick = 0;
    p->u3.runticks = 0;
  }
}
```

### 3.1.2 `mlfq_yield()`

When process get timer interrupt (not syscall yield) mlfq process ignore interrupt until run their time quantum. `ticklimit` return time qunantum according to priority

```c
int
ticklimit(int priority)
{
  if (priority == 0) return 1;
  if (priority == 1) return 2;
  if (priority == 2) return 4;
  panic("ticklimit get wrong priority");
  return -1;
}

void
mlfq_yield(void)
{
  struct proc* p = myproc();
  if (p->u2.tick < ticklimit(p->u1.priority)) {
    p->u2.tick++;
    p->u3.runticks++;
    ptable.mlfq.tick++;
    check_down_priority(p);
  } else {
    p->u2.tick = 0;
    yield();
  }
}
```

### 3.1.3 `mlfq_run()`

`mlfq_run` pick process that have higher priority. and run that process.

```c
void
mlfq_run(struct cpu* c)
{
  // ...
  // check min priority
  if (ptable.mlfq.priority != min) {
    // Level Change
    ptable.mlfq.priority = min;
    ptable.mlfq.index = 0;
  }
  // ...
  // find using round robin
  if (find) {
    c->proc = p;
    // ...
    switchuvm(p);
    p->state = RUNNING;
    swtch(&(c->scheduler), p->context);
    switchkvm();
    c->proc = 0;
  }
}
```

### 3.1.4 `boost()`

`boost` be called when mlfq run 100ticks. `boost` init all process (priority = 0, tick = 0, runtick = 0)

```c
if (ptable.mlfq.tick >= 100) boost();

void
boost(void)
{
#if DEBUG
  cprintf("[do boosting]\n");
#endif
  ptable.mlfq.priority = 0;
  ptable.mlfq.index = 0;
  ptable.mlfq.tick = 0;
  struct proc* p;
  for (p = ptable.proc; p< &ptable.proc[NPROC]; p++) {
    if (p->type == 'm' && p->state == RUNNABLE) {
      p->u1.priority = 0;
      p->u2.tick = 0;
      p->u3.runticks = 0;
    }
  }
}
```
<br>
### 3.2 Stride Scheduling

![mlfq](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj2/2.png)

#### 3.2.1 stride scheduling with min heap priority queue

priority queue sort by process passvalue. If passvalue is low, that locate in high position(tree)

```c
/* priority queue function */
int comparenode(struct proc *low, struct proc *high)
void swap(struct proc** p1, struct proc** p2)
void shiftup(int index)
void shiftdown(int index)
void push(struct proc *p)
void pop(void)
```

#### 3.2.2 `stride_yield()`

When process get timer interrupt (not syscall yield), stride process sort priority queue.

```c
void
stride_yield(void)
{
  struct proc* p = ptable.stride.p[1];
  pop();
  push(p);
  p->u1.passvalue += p->u3.stride;
  yield();
}
```

#### 3.2.3 `stride_run()`

scheduler call `stride_run`. Stride process sort priority queue and run. If process's state not runnable, just sort priority queue

```c
void
stride_run(struct cpu *c)
{
  struct proc* p;
  if (ptable.stride.cntproc > 0) {
    p = ptable.stride.p[1];
    if (p->state != RUNNABLE) {
      pop();
      push(p);
      p->u1.passvalue += p->u3.stride;
      return ;
    }
    c->proc = p;
    switchuvm(p);
    p->state = RUNNING;
    swtch(&(c->scheduler), p->context);
    switchkvm();
  }
}
```

#### 3.2.4 `set_cpu_share()`

`set_cpu_share` set process tickets, stride = 1000 / tickets, and *total_cpu_share <= 80*. **but it is relative variable, so if stride (10%) process only exists, it occupy 100%**
```c
int
set_cpu_share(int tickets)
{
  if (tickets == 0) return -1;
  struct proc* p = myproc();
  acquire(&ptable.lock);
  if (p->type == 'm') {
    if (ptable.stride.total_tickets + tickets > 80) return -1;
    ptable.stride.total_tickets += tickets;
    p->u2.tickets = tickets;
    p->u3.stride = 1000 / tickets;
    if (ptable.stride.cntproc == 0) {
      p->u1.passvalue = ptable.mlfq.passvalue;
    } else {
      p->u1.passvalue = ptable.stride.p[1]->u1.passvalue;
    }
    p->type = 's';
    push(p);
  } else {
    int future_tickets = ptable.stride.total_tickets + tickets - p->u2.tickets;
    if (future_tickets > 80) return -1;
    ptable.stride.total_tickets = future_tickets;
    p->u2.tick = tickets;
    p->u3.stride = 1000 / tickets;
  }
  release(&ptable.lock);
  return tickets;
}

```
<br>
### 3.3 MLFQ + Stride Scheduling Flow

#### 3.3.1 scheduler flow

![mlfq](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj2/3.png)

When process allocating, It has `MLFQ` type 

```c
static struct proc*
allocproc(void)
{
  // ...
  p->type = 'm';
  p->u1.priority = 0;
  p->u2.tick = 0;
  p->u3.runticks = 0;
  return p;
}
```

Scheduler pick process following rules
1. if stride proc count == 0, run mlfq (`mlfq_run`)
2. if stride proc count > 0, compare min of stride process's passvalue and mlfq passvalue. pick lower passvalue. (`stride_run`, `mlfq_run`)

```c
void
scheduler
{
  //...
  if (ptable.stride.cntproc > 0) {
    if (ptable.mlfq.passvalue <= ptable.stride.p[1]->u1.passvalue) {
      // MLFQ using STRIDE
      ptable.mlfq.passvalue += (1000 / (100 - ptable.stride.total_tickets));
      mlfq_run(c);
    } else {
      // STRIDE using STRIDE
      stride_run(c);
    }
  } else {
    // JUST MLFQ
    mlfq_run(c);
  }
    /...
}
```

#### 3.3.2 `yield()`

Timer interrupt call `yield()`. Our operating system yield divide two type (`mlfq_yield`, `stride_yield`);

```c
if(myproc() && myproc()->state == RUNNING &&
  tf->trapno == T_IRQ0+IRQ_TIMER) {
  if (myproc()->type == 'm') { 
    mlfq_yield();
  } else {
    stride_yield();
  }
}
```


#### 3.3.3 `exit()`

when process's type is stride, exit have to pop process and reduce total_tickets.

```c
void
exit(void)
{
  if (curproc->type == 's') {
    ptable.stride.total_tickets -= curproc->u2.tickets;
    pop();
  }
}
```
<br>
## 4. result

![mlfq](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj2/4.png)


