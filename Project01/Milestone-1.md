# Milestone 1
> The First Milestone.  
> Design new scheduler with MLFQ and Stride on the abstraction
> level.  
> Follow steps below, because it should be implemented incrementally.  
> 1) First step: MLFQ
> - 3-level feedback queue
> - Each level of queue adopts Round Robin policy with different time quantum
> - Each queue has different time allotment
> - To prevent starvation, priority boost is required
> 2) Second step: Combine the stride scheduling algorithm with MLFQ
> - Make a system call (i.e. cpu share) that requests the portion of CPU and
> guarantees the calling process to be allocated that CPU time.
> - Total stride processes are able to get at most 80% of CPU time. Exception
> handling is needed for exceeding request.
> - The rest 20% of CPU time should run for the MLFQ scheduling which is the
> default scheduling in this project
> - Due Date: April 10

## MLFQ
MLFQ(Multi Level Feedback Queue)는 RR(Round Robin)의 단점을 보완한 알고리즘입니다.  
하나의 queue와 time quantum을 사용하는 RR과 다르게, MLFQ에서는priority를 추가해 여러 개의 queue와 time quantum을 사용합니다.  
이번 Project01에서 구현할 MLFQ는 다음과 같은 규칙으로 동작합니다.

1. priority가 높은 queue 부터 실행시키고, 같은 priority의 queue 내에서는 RR을 적용한다
2. append 되는 proc은 highest priority를 가진다
3. 한 번의 실행에서 time quantum을 초과하면 priority를 한 단계 낮춘다
4. CPU의 총 점유 시간이 time allotment를 초과하면 priority를 한 단계 낮춘다
5. 일정 시간마다 priority boost를 진행해 starvation을 방지한다

Project01에서는 아래 3개의 priority만 사용됩니다 

1. highest priority
2. middle priority
3. lowest priority

각 priority에 해당하는 time quantim, time allotment는 과제 명세에 의해 아래 표와 같이 설정됩니다.

| priority | time quantum | time allotment |
| ------ | ------ | ------ |
| highest | 1 tick | 5 ticks |
| middle | 2 ticks | 10 ticks |
| lowest | 4 ticks |  |

### 추상화
#### queue
MLFQ는 queue 자료구조를 사용합니다. 따라서 `struct proc*`를 저장할 수 있는 queue 구조체 `lmfqueue`가 필요합니다.  
`lmfqueue`는 queue 자료구조가 제공해야 하는 push, pop을 모두 지원합니다.

- `void lmfqueueinit()`  
    전역 `lmfqueue` 구조체를 초기화합니다.
- `int lmfqueuepush(struct proc*)`  
    `lmfqueue` 구조체에 `struct proc*`를 push합니다  
    성공할 경우 0, 실패할 경우 0이 아닌 값을 반환합니다
- `struct proc* lmfqueuetop()`  
    `lmfqueue` 구조체의 맨 앞 element를 가져옵니다  
    queue가 비어있을 경우 NULL(0)을 반환합니다
- `int lmfqueuepop()`  
    `lmfqueue` 구조체의 맨 앞 element를 pop합니다  
    성공할 경우 0, 실패할 경우 0이 아닌 값을 반환합니다

##### 세부 구현
xv6의 `param.h`를 보면, 다음과 같이 process의 최대 개수가 지정되어 있습니다.

```c
#define NPROC        64  // maximum number of processes
```

그리고 LMFQ의 특성상 queue의 push와 pop이 자주 일어납니다.

따라서 `lmfqueue`는 circular queue로 구현해야 효율적일 것이라고 추측할 수 있습니다.

#### MLFQ
MLFQ 알고리즘을 구현하기 위해 필요한 정보를 모두 담은 구조체를 `mlfq`라고 부르겠습니다.  
이 때 `mlfq` 구조체가 제공해야 할 interface는 다음과 같을 것이라고 추측할 수 있습니다.

- `void mlfqinit()`
    전역 `mlfq` 구조체를 초기화합니다
- `int mlfqpush(struct proc*)`  
    새 process를 MLFQ에 추가합니다
- `struct proc* mlfqnext()`  
    MLFQ Algorithm을 이용해 이번에 실행해야 할 proc을 선택합니다  
    runnable한 proc이 없는 등의 이유로 실패할 경우 NULL(0)을 반환합니다
- `void mlfqboost()`  
    MLFQ Algorithm의 규칙에 따라 boost를 진행합니다


```c
// param.h
#define NLEVEL       3  // number of MLFQ

struct
{
  struct proc *q[NPROC];
  int rear;
  int front;
} lmfqueue;

// proc.c
struct
{
  int quantum[NLEVEL];
  int allotment[NLEVEL - 1];
  struct lmfqueue queue[NLEVEL];
} lmfqtable;
```

## Stride
Stride Scheduling은 process에 일정량의 CPU 사용률을 보장해 줄 수 있는 알고리즘입니다.  
각 process가 가진 ticket의 수에 반비례하는 stride라는 값을 pass value에 더해가며, pass value가 작은 process를 우선해서 실행합니다.  

### 추상화
#### stride
stride 알고리즘을 구현하기 위해 필요한 정보를 모두 담은 구조체를 `stride`라고 부르겠습니다.  
이 때 `stride` 구조체가 제공해야 할 interface는 다음과 같을 것이라고 추측할 수 있습니다.

- `void strideinit()`
    전역 `stride` 구조체를 초기화합니다
- `int stridepush(struct proc*, int ticket)`  
    새 process를 stride에 추가합니다
- `struct proc* stridenext()`  
    stride Algorithm을 이용해 이번에 실행해야 할 proc을 선택합니다  
    runnable한 proc이 없는 등의 이유로 실패할 경우 NULL(0)을 반환합니다

##### 세부 구현
stride algorithm에서는 'pass value가 작은 process 찾기' 작업이 매 번 일어납니다.  
위 작업을 효율적으로 진행하려면 priority queue를 이용하면 됩니다.

xv6의 `param.h`를 보면, 다음과 같이 process의 최대 개수가 지정되어 있습니다.

```c
#define NPROC        64  // maximum number of processes
```

고정 길이의 배열로 priority queue를 구현하면 효율적일 것입니다.

## Combine the stride scheduling algorithm with MLFQ
먼저 xv6에 구현되어 있는 기본 scheduler 코드를 보면...

```c
void scheduler(void)
{
  struct proc *p;
  struct cpu *c = mycpu();
  c->proc = 0;

  for (;;)
  {
    // Enable interrupts on this processor.
    sti();

    // Loop over process table looking for process to run.
    acquire(&ptable.lock);
    for (p = ptable.proc; p < &ptable.proc[NPROC]; p++)
    {
      if (p->state != RUNNABLE)
        continue;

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

위와 같습니다.  
단순히 `ptable`을 순회하며, runnable한 process가 있다면 `swtch` 하는, Round Robin 방식으로 구현이 되어 있습니다.  
이를 의사 코드(python)로 단순화해서 나타내면 다음과 같습니다.

```python
def scheduler():
  while True:
    for p in ptable:
      if p is runnable:
        run(p)
```

만약 여기에 MLFP를 적용한다면 다음과 같이 될 것입니다.

```python
def schedular():
  while True:
    p = mlfpnext()
    if p is not NULL:
        run(p)
```

역시 Stride를 적용한다면 다음과 같이 될 것입니다.

```python
def scheduler():
  while True:
    p = stridenext()
    if p is not NULL:
        run(p)
```

이제 이 둘을 잘 조합해서, 과제 명세에 맞게 xv6에 적용해야 합니다.  
과제 명세에 의해, MLFQ Scheduler에 20% 이상의 CPU 사용률을 보장해 줘야 합니다.  
이를 조절하기 위해서 사용될 Scheduler를 Main Scheduler라고 부르겠습니다. 이 경우 아래와 같이 구현하면 됩니다.

1. MLFQ Scheduler는 Main Scheduler에서 100의 Ticket을 갖는다.
2. 만약 Stride Scheduler에 process가 push될 경우, 해당 process가 요구한 Ticket 만큼 MLFQ Schduler의 Ticket을 감소시키고, Stride Scheduler의 Ticket을 증가시킨다.
  이 경우 pass value의 설정에 문제가 생깁니다. MLFQ Scheduler만 오랜 시간동안 동작했다면 MLFQ pass가 Stride pass보다 매우 커, starvation이 발생하게 됩니다. 이 경우 pass value가 비슷해질 때 까지 MLFQ Scheduler가 CPU의 20% 이상을 점유하지 못할 수도 있습니다.  
  이 문제점을 해결하기 위해, Stride Scheduler에 process가 push 될 때마다 pass value들을 0으로 초기화 한다면, 취약점이 발생합니다.  
  Stride Scheduler에 process를 계속 push하고, pop하는 것을 반복한다면 계속 pass value가 0으로 초기화 될 것이고, pass value가 같을 때 우선시되는 Scheduler가 CPU를 독점적으로 사용하게 됩니다.  
  이를 방지하기 위해서는 아래와 같은 조건으로 pass value를 업데이트 하면 됩니다.  
    pass value가 큰 쪽을 BIG, 작은 쪽을 SMALL이라 하겠습니다.

    1. BIG pass > SMALL pass + BIG Stride 라면 두 pass 모두를 0으로 만든다.  
    2. BIG pass <= SMALL pass + BIG Stride 라면 pass를 바꾸지 않는다.  
    3. pass가 동일하다면 stride가 큰 쪽을 우선시한다 

    위와 같은 규칙을들 이용하면 starvation과 monopolize를 방지할 수 있습니다.  
    1번 규칙에서 pass를 0으로 만들기 때문에, 한 scheduler만 오랜 시간 동작하다 다른 scheduler가 추가되었을 때 starvation이 발생하는 문제를 해결할 수 있습니다.  
    예를 들어, 각각의 stride가 1와 4라고 가정하겠습니다.  (Stride: 1, MLFQ: 4)
    그리고 매 tick 마다 악의적인 process가 Stride에 push-pop 되고 있다고 가정하겠습니다
    이 경우, 제 규칙대로라면 아래와 같이 실행됩니다
    | Stride pass | MLFQ pass | run | 설명 |
    | 0 | 0 | MLFQ | 3번 규칙에 의해 MLFQ |
    | 0 | 4 | stride | 4 > 0 + 4는 성립되지 않으니 pass가 변하지 않음 |
    | 1 | 4 | Stride | 4 > 1 + 4는 성립되지 않으니 pass가 변하지 않음 |
    | 2 | 4 | Stride | 4 > 2 + 4는 성립되지 않으니 pass가 변하지 않음 |
    | 3 | 4 | Stride | 4 > 3 + 4는 성립되지 않으니 pass가 변하지 않음 |
    | 4 | 4 | MLFQ | 3번 규칙에 의해 MLFQ |
    | 반 | 복 | 됨 | 1/4 비율이 맞음!!! |

    
    1번으로 MLFQ Scheduler만 오랜 시간 동작하다 Stride가 추가되었을 때 starvation이 발생하는 문제를 해결할 수 있습니다.  
    2번으로 Stride push-pop 반복을 통한 monopolize를 방지할 수 있습니다. (완전히 해결된 것은 아닙니다)  
    3번으로 Stride push-pop이 반복되는 상황에서, MLFQ Scheduler가 최소한 CPU의 20% 이상을 점유하도록 할 수 있습니다.
     
      

3. Stride 알고리즘과 유사한 원리로, MLFQ Scheduler와 Stride Scheduler의 CPU 점유율을 Ticket의 개수에 맞게 조정한다
4. MLFQ Scheduler의 Ticket은 20보다 작아질 수 없다

위 알고리즘을 python 의사코드로 작성하면 다음과 같이 됩니다

```python
def scheduler():
  while True:
    if mlfqpass < stridepass:
      p = mlfqnext() or stridenext()
    else:
      p = stridenext()

    mlfqpass += mlfqstride
    stridepass += stridestride
   
    run(p)

def stridepush(proc, ticket):
  if mlfqticket - ticket < 20:
    raise Exception

  mlfqticket -= ticket
  strideticket += ticket
  
  mlfqstride = 100 / mlfqticket
  stridestride = 100 / strideticket
  
  mlfqpass = 0
  stridepass = 0
```

위와 같이 MLFQ와 Stride를 비슷한 취급을 받게 할 예정이고, 이를 위해 저는 MLFP Schedular와 Stride Schedular가 비슷한 interface를 갖도록 구현할 예정입니다.  
process가 schedular에 추가될 때 필요한 push (mlfppush, stridepush), 다음에 실행할 process를 가져올 때 필요한 next (mlfpnext, stridenext) 등이 예시입니다.  
이런 방식으로 추상화를 해 놓으면 추후에 다른 Schduler로 알고리즘을 변경하거나, Schduler를 추가하기 쉽다는 장점이 있습니다.

