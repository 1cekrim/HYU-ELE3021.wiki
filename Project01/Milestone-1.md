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

## Combine the stride scheduling algorithm with MLFQ
과제 명세에 의해, MLFQ scheduler에 20% 이상의 CPU 사용률을 보장해 줘야 합니다.  

