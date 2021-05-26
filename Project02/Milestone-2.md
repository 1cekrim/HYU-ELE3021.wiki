# Milestone 2

> 1. Interaction with system calls in xv
> 2. Interaction with the schedulers that you implemented in Project 1: MLFQ and Stride.

## LWP (Light-Weight Process)

> LWP를 부모 프로세스와 자원을 공유하는 별도의 process로 취급 (clone)  
> 장점  
> 기존 proc 구조체에 flag를 추가하는 정도로 기존 코드 (wait, exit, fork)를 재사용 할 수 있다  
> Thread에서 Thread를 생성하는 상황을 구현하기 쉽다 (이미 fork가 해당 기능을 제공)  
> 단점: TCB 보다 메모리 낭비가 심함

Milestone 1에서 언급했듯 따로 Thread Control Block(TCB)을 만들지 않는 방식으로 구현했습니다.  
따라서 모든 Thread는 `ptable`에 위치하게 됩니다. 하나의 Process에 속한 Thread은 `pgroup`이라고 명명된 Linked list로 관리됩니다.  

```c
struct linked_list pgroup;  // pgroup에 속한 proc들의 linked list
struct proc* pgroup_master; // master thread
struct spinlock pgroup_lock;// lock (exit, growproc...)
```

Linux의 경우, Thread는 Process와 pid를 공유하고, 고유한 tid를 가집니다. 제 프로젝트에서도 비슷하게 `pid`가 Linux의 tid, `pgid`가 Linux의 pid와 같은 의미를 가집니다.  

### clone

제 프로젝트에서는 Thread를 Process와 비슷하게 취급하므로, `fork`와 `thread_create`의 구현이 비슷하게 됩니다.  
따라서 둘 모두에서 사용할 수 있는 `clone`을 추가했습니다.  
`clone`은 `struct clone_args` 구조체를 인자로 받아, 적절한 작업을 수행합니다.  

```c
// thread_create
struct clone_args args = { .mode          = CLONE_THREAD,
                            .args          = arg,
                            .start_routine = start_routine,
                            .lock          = &ptable.lock };
int lwpid = clone(args);

// fork
struct clone_args args = { .mode          = CLONE_NONE,
                            .args          = 0,
                            .start_routine = 0,
                            .lock          = &ptable.lock };
return clone(args);
```

`thread_create`의 경우 `CLONE_THREAD` 플래그를 `mode`로 넘기고, `fork`에서는 `CLONE_NONE` 플래그를 `mode`로 넘깁니다. 이 플래그의 값에 따라 자원 공유 정도가 결정되게 됩니다.  
`start_routine`, `args`는 `clone`에서만 사용됩니다. `fork`에서는 `forkret`을 통해 `fork`를 호출한 위치로 이동하고, `thread_create`에서는 user stack을 변조해 `forkret`이 `start_routine(arg)`를 호출하도록 합니다.  
`lock`의 경우 둘 모두 동일하게 사용됩니다. `lock`에 NULL(0)을 넣을 경우, `clone` 함수 내부에서 아무런 lock도 acquire 하지 않게 됩니다. 프로젝트 초기에 디버깅을 위해 추가된 인자입니다.  

`CLONE_THREAD` 모드에서 새로 생성되는 프로세스는 `pgroup_master`와 stack을 제외한 모든 자원을 공유합니다.  

```c
// page directory를 공유함
// type(pgdir): struct pde_t*
// 단순 값 복사로도 같은 객체를 공유하게 할 수 있음
np->pgdir = pgmaster->pgdir;

// stack을 새로 할당
np->sz = allocpageuvm(pgmaster->pgdir, &pgmaster->stackbin, pgmaster->sz, 2);

// file stream, current working directory 복사 (참조 카운트 증가 X)
for (i = 0; i < NOFILE; i++)
  if (pgmaster->ofile[i])
    np->ofile[i] = pgmaster->ofile[i];
np->cwd = pgmaster->cwd;
```

새롭게 stack을 할당 받을 때, guard 페이지를 추가해줍니다. 이 때 스택의 구조는 아래 코드의 주석과 같게 됩니다.  

```c
// | ---------- |  <- np->sz
// |  new stack |
// | ---------- |  <- np->sz - 1 * PGSIZE
// |  guard     |
// | ---------- |  <- np->sz - 2 * PGSIZE
// |  stack     |
// | ---------- |
clearpteu(pgmaster->pgdir, (char*)(np->sz - 2 * PGSIZE));
```

기존 `allocuvm`은 페이지를 sz가 증가하는 방향으로만 할당할 수 있었습니다. 하지만 제가 구현한 `allocpageuvm`의 경우에는 sz가 자유롭게 할당되므로, `pgmaster->sz`와 `np->sz` 중 큰 값을 `pgmaster->sz`에 넣도록 했습니다.  

```c
pgmaster->sz = np->sz > pgmaster->sz ? np->sz : pgmaster->sz;
```

`forkret` 실행 이후, user mode에서 `start_routine(arg)`가 호출되도록 해야 합니다. 이를 위해 x86 calling convention에 맞춰 스택에 값을 넣어주고, `eip`를 `start_routine`으로 만들어줍니다.  

```c
np->tf->esp = np->sz;
np->tf->eip = (uint)start_routine;

// start_routine(arg);
// return 0xdeadbeef
// TODO: 과제에서는 thread가 항상 exit를 호출하지만, 실제로는 그러지 않을 수
// 있으므로 예외처리 필요
np->tf->esp -= sizeof(void*);
*((uint*)np->tf->esp) = (uint)arg;
np->tf->esp -= sizeof(void*);
*((uint*)np->tf->esp) = 0xdeadbeef;
```

이번 과제에서는 모든 thread가 명시적으로 `thread_exit`를 호출합니다. 따라서 `0xdeadbeef`로 `ret`되는 일이 발생하지 않아야 합니다. 만약 `ret` 된다면 trap 14가 발생하고, 이는 stack 또는 trapframe이 오염되었다는 의미입니다.  

나머지 코드는 기존 `fork`와 같습니다.  

### allocproc

`allocproc`은 process를 allocate 할 때 사용되는 함수입니다. `allocproc`은 `clone`를 호출할 때 호출됩니다.

```c
enum CLONEMODE mode           = args.mode;
void* (*start_routine)(void*) = args.start_routine;
void* arg                     = args.args;
struct spinlock* lock         = args.lock;

// Allocate process.
if ((np = allocproc(mode, args.lock)) == 0)
{
  return -1;
}
```

`CLONE_THREAD`의 경우, `allocproc`에 의해 allocate되는 process는 부모 프로세스의 `pgroup`에 속해야 합니다.  
이 경우 `pgroup_master`를 부모 프로세스와 같게 만들고, `pgroup_master`의 `pgroup` linked list에 `p`를 추가해줍니다.  

```c
// allocproc
p->pgroup_current_execute = (mode & CLONE_THREAD) ? (struct proc*)0xdeadbbbb : p;
p->pgroup_master = (mode & CLONE_THREAD) ? myproc()->pgroup_master : p;
p->pgid          = p->pgroup_master->pid;
linked_list_init(&p->pgroup);
linked_list_init(&p->stackbin);
if (mode & CLONE_THREAD)
{
  linked_list_push_back(&p->pgroup, &p->pgroup_master->pgroup);
} 
```

`pgroup`에서 `pgroup_master`만이 scheduling(MLFQ, Stride)의 대상이 됩니다.

```c
// allocproc
if (is_pgroup_master(p) && mlfqpush(p))
{
panic("allocproc: mlfqpush failure");
}

if ((p->kstack = kalloc()) == 0)
{
  p->state = UNUSED;
  if (is_pgroup_master(p))
  {
    ACQUIRE;
    // rollback
    schedremoveproc(p);
    RELEASE;
  }
  return 0;
}
```

나머지 코드는 기존 `allocproc`과 같습니다.

### allocpageuvm, freepageuvm

기존 `allocuvm`, `deallocuvm`은 페이지를 마치 stack 자료구조처럼 다루도록 구현되어 있습니다.  
기존 xv6에서는 페이지를 stack으로 다뤄도 상관이 없습니다.  
하지만 Thread가 반복해서 추가/제거 될 경우 external fragmentation가 발생해, 가상메모리 공간이 남음에도 불구하고 Thread 생성이 불가능해지는 문제가 발생합니다.  

이 문제를 해결하기 위해서는 Thread가 `thread_exit`되며 사용하지 않게 된 page를 재사용 할 수 있도록 해야 합니다. 이 역할을 하는 함수가 `allocpageuvm`, `freepageuvm`입니다.  
이 두 함수는 반환된 page를 `stackbin`이라는 공간에 저장하고, 페이지 할당 요청이 들어왔을 때 `stackbin`의 페이지를 우선적으로 배정해 주는 방식으로 페이지의 재사용을 구현합니다.  
각 페이지는 아래와 같이 되어있습니다.  

|   4 byte   |   4 byte   |  
|   4 byte   |   4 byte   |  
... 4KB

반환된 페이지는 `stackbin_header`를 페이지 맨 윗 공간에 할당받게 되며, `struct linked_list list`에 의해 `stackbin`에 포함되게 됩니다.  

| 0x1234abcd |  pagecnt   |  
|     sz     |    list    |  
... 4KB

```c
struct stackbin_header
{
  uint magic;
  uint pagecnt;
  uint sz;
  struct linked_list list;
};
```

`stackbin`을 이용해 `thread_exit`된 thread의 스택 영역을 재사용하고, 이 영역은 항상 2 page로 고정되어 있으므로 external fragmentation이 발생하지 않게 됩니다.  
덕분에 thread의 생성/제거가 최대 thread 수에 아무런 영향을 주지 않게 됩니다.  

![page](uploads/d410abd22a36fa574f9593a62b2c3da5/page.png)

#### allocpageuvm

아래와 같이 사용합니다.  

```c
// clone
np->sz = allocpageuvm(pgmaster->pgdir, &pgmaster->stackbin, pgmaster->sz, 2);

int allocpageuvm(pde_t* pgdir, struct linked_list* head, uint sz, uint pagecnt)
```

`stackbin`이 비어 있을 경우, `allocuvm`을 통해 새 페이지를 할당받습니다.  

```c
if (linked_list_is_empty(head))
{
  return allocuvm(pgdir, sz, sz + pagecnt * PGSIZE);
}
```

`stackbin`이 비어 있지 않을 경우, `stackbin` 전체를 순회하며, 요청받은 `pagecnt`보다 크거나 같은 크기를 가진 요소를 찾습니다.  
만약 external fragmentation으로 인해 이런 요소가 없다면 `merge`, `split` 등을 진행해야 하지만, 현재 `allocpageuvm`은 항상 `pagecnt = 2`으로만 동작하므로 이 둘은 구현하지 않았습니다.  

```c
// TODO: merge 구현
if (!header)
{
  panic("not supported: merge stackbin");
}

// TODO: split 구현
if (header->pagecnt != pagecnt)
{
  panic("not supported: split stackbin");
}
```

`stackbin`에서 적절한 페이지를 찾았다면, 페이지를 0으로 초기화하고 반환합니다.  

```c
linked_list_remove(&header->list);

int result = header->sz;

// stackbin 헤더를 지움 (취약점 방지)
memset(header, 0, sizeof(header));

return result;
```

#### freepageuvm

`freepageuvm`은 단순히 요청받은 페이지들을 `stackbin`에 추가하는 작업만 수행합니다.  

```c
int
freepageuvm(pde_t* pgdir, struct linked_list* head, uint sz, uint pagecnt)
{
  uint a = PGROUNDUP(sz);
  pte_t* pte = walkpgdir(pgdir, (char*)a, 0);
  
  struct stackbin_header* header = P2V(PTE_ADDR(*pte));
  header->magic = stackbin_magic;
  header->pagecnt = pagecnt;
  header->sz = sz;
  linked_list_init(&header->list);
  linked_list_push_back(&header->list, head);

  return 0;
}
```

## Interaction with system calls in xv

### kill

오직 `pgroup_master`만이 `kill`의 대상이 될 수 있습니다.  
따라서 xv6 내에서 `proc->killed`에 직접 접근하지 않고, `is_killed`, `set_killed`를 통해 접근하도록 했습니다.  

```c
static inline int is_killed(struct proc* p)
{
  // p->pgroup_master가 유효한지 확인
  // 유효하지 않다 -> p 자신 반환 (일반적으로 0)
  if (p->pgroup_master)
  {
    return p->pgroup_master->killed;
  }
  else
  {
    return p->killed;
  }
}

static inline void set_killed(struct proc* p, int killed)
{
  p->pgroup_master->killed = killed;
}
```

위와 같이 `p`가 속한 `pgroup`의 master process에게 kill 신호를 대신 사용하도록 했습니다.  
아래는 그 예시입니다.  

```c
int
kill(int pid)
{
  struct proc* p;

  acquire(&ptable.lock);
  for (p = ptable.proc; p < &ptable.proc[NPROC]; p++)
  {
    if (p->pid == pid)
    {
      set_killed(p, 1);
      // Wake process from sleep if necessary.
      if (p->state == SLEEPING)
        p->state = RUNNABLE;
      release(&ptable.lock);
      return 0;
    }
  }
  release(&ptable.lock);
  return -1;
}
```

### exit

`exit`는 현재 실행 중인 process를 종료하는 기능을 갖고 있습니다.  
이는 thread에서 `exit`를 호출할 때 전체 process가 종료되어야 한다는 의미이고, 제 구현으로 말하자면 `pgroup`에 속한 모든 프로세스를 종료시켜야 한다는 의미입니다.  

xv6의 기존 `exit` 구현체에서는 file stream을 반환하는 부분을 lock으로 보호하지 않습니다. 왜냐하면, 모든 process가 각자 고유한 `ofile`과 `cwd`를 갖기 때문입니다.  
하지만 제 thread 구현에서, `pgroup`에 속한 모든 process들은 `pgroup_master`의 `ofile`과 `cwd`를 참조하고 있습니다. 이로 인해 제 구현에서 file stream의 반환은 단 한번, atomic하게 동작해야 합니다.  

이를 위해 처음에는 해당 부분을 `pgroup_lock`으로 보호하려 했지만 수정해야 하는 로직의 복잡도가 높아 포기했습니다. 왜냐하면, file stream을 반환하는 작업은 disk io를 기다리기 `sleep` 하는데, critical section 내에서는 `sleep`이 불가능하게 설계되어 있기 때문입니다.  
이 부분을 수정하는 것은 어렵고, 수정한다 해도 성능이 낮아질 것이 자명하기 때문에, 이 부분을 lock으로 보호하는 것은 포기했습니다.

대신, `pgroup_master`가 아닌 process가 `exit` syscall을 호출할 경우, `pgroup_master`에게 `kill` signal을 보내도록 구현했습니다.  
kill signal을 보내는 것은 비용이 저렴해 여러 번 실행돼도 괜찮고, 기존 xv6의 `exit`를 조금만 수정해도 되어 효율적이라고 생각했습니다.

```c
// exit

if (!is_pgroup_master(curproc))
{
  acquire(&ptable.lock);
  set_killed(pgmaster, 1);
  pgmaster->state = RUNNABLE;
  curproc->chan  = (void*)-1;
  curproc->state = SLEEPING;
  pgroup_sched();
  panic("exit pgroup sched");
}
```

`ptable.lock`으로 보호되는 critical section 안에서, `pgroup_master`에 kill signal을 보냅니다.  
그 다음, `exit`를 호출한 thread가 다시 스케줄링 되는 것을 막기 위해 `state`를 `SLEEPING`으로 만들어줍니다.  
그리고 `pgroup_sched`를 호출해 `pgroup_master`가 kill signal을 받을 수 있도록 합니다.  

kill signal을 받은 `pgroup_master`는 `exit`를 호출하게 됩니다. 다른 부분은 모두 기존 `exit`와 같고, `sched` 직전에 `pgroup` 내 모든 thread들의 `state`를 `ZOMBIE`로 만들어 줍니다.  

```c
// Jump into the scheduler, never to return.
pgmaster->state = ZOMBIE;

// pgroup 전체를 ZOMBIE로 만듦 (exit된 thread가 동작하는 것을 방지)
for (struct linked_list* pos       = pgmaster->pgroup.next;
    pos != &pgmaster->pgroup; pos = pos->next)
{
container_of(pos, struct proc, pgroup)->state = ZOMBIE;
}

sched();
```

### fork

`fork`의 경우 [`clone`](#clone) 부분에서 설명했습니다.  

```c
int
fork(void)
{
  struct clone_args args = { .mode          = CLONE_NONE,
                              .args          = 0,
                              .start_routine = 0,
                              .lock          = &ptable.lock };
  return clone(args);
}
```

### exec

`pgroup_master`에서만 `exec`를 호출한다 가정한다면 기존 xv6의 구현을 거의 그대로 사용할 수 있습니다.  
이는 `exit`과 비슷한데, `exit`를 구현했던 것처럼 `exec`에 대한 signal을 추가하는 것은 비효율적입니다. 그래서 `exec`를 호출한 thread를 `pgroup_master`로 만들어 버리는 방식으로 구현하기로 결정했습니다.  

```c
// exec
pushcli();
if (!is_pgroup_master(curproc))
{
  change_sched(curproc->pgroup_master, curproc);
}
clear_threads_exec();
popcli();
```

`change_sched`는 scheduler(MLFQ, Stride)의 자료구조에 저장되어 있는 `struct proc* curproc->pgroup_master` 값을 단순히 `struct proc* curproc`으로 교체해 주는 기능을 갖고 있습니다.  

```c
void
change_sched(struct proc* before, struct proc* after)
{
  if (before->schedule.sched == SCHEDMLFQ)
  {
    // mlfq
    // TODO: linear search -> 비효율적
    // TODO: mlfq를 linked list로, scheduler에 자신의 위치를 저장 등
    for (int i = 0; i < MSIZE; ++i)
    {
      if (mlfq.q[before->schedule.level].q[i] == before)
      {
        mlfq.q[before->schedule.level].q[i] = after;
      }
    }
  }
  else
  {
    for (int i = 0; i < masterscheduler.pq.size; ++i)
    {
      if (masterscheduler.pq.data[i].value == before)
      {
        masterscheduler.pq.data[i].value = after;
      }
    }
  }
  after->pgroup_current_execute = after;
}
```

물론 이렇게 스케줄러에 있는 값을 바꾸기만 한다고 `pgroup_master`를 바꿀 수 있는 것은 아닙니다. 하지만 어차피 `exec`에서 프로세스의 pgdir, user stack 등을 새로운 elf 파일을 기반으로 덮어씌우기 때문에, 이는 문제가 되지 않습니다.  

여러 thread가 동시에 `exec`를 수행하는 것을 방지하기 위해, `pushcli`, `popcli`로 보호되는 영역 안에서 `clear_threads_exec`를 호출합니다.  

```c
void
clear_threads_exec(void)
{
  struct proc* curproc = myproc();

  // 자기자신을 제외한 모든 쓰레드를 exit
  for (struct linked_list *pos = curproc->pgroup.next, *next = pos->next;
      pos != &curproc->pgroup; pos = next, next = pos->next)
  {
    struct proc* p = container_of(pos, struct proc, pgroup);
      for (int fd = 0; fd < NOFILE; fd++)
      {
        p->ofile[fd] = 0;
      }
    p->cwd = 0;
  }

  free_threads(curproc);
  curproc->pgroup_master = curproc;
}

void
free_threads(struct proc* p)
{
  for (struct linked_list *pos = p->pgroup.next, *next = pos->next;
       pos != &p->pgroup; pos = next, next = pos->next)
  {
    struct proc* t = container_of(pos, struct proc, pgroup);
    kfree(t->kstack);
    t->kstack  = 0;
    t->pid     = 0;
    t->pgid    = 0;
    t->parent  = 0;
    t->name[0] = 0;
    set_killed(t, 0);
    t->state = UNUSED;

    linked_list_remove(pos);
    linked_list_init(&t->pgroup);
    t->pgroup_master          = 0;
    t->pgroup_current_execute = 0;
  }
}
```

`exec`를 위해 자기 자신을 제외한 모든 쓰레드를 종료시킵니다.  
이 과정이 끝나면 `exec`를 처음으로 호출한 thread만 `pgroup_master`로서 `pgroup`에 남게 되므로, 여러 thread가 동시에 `exec`를 호출한다 하더라도 문제가 발생하지 않습니다.  

### sbrk

`sbrk`은 내부적으로 `growproc`을 호출합니다.  
`growproc`에서는 단순히 `pgmaster->sz`를 증가시키는 방향으로 페이지를 할당해줍니다.  
이 때, 여러 thread가 `sbrk`를 호출할 경우 `pgmaster->sz`가 오염될 수 있는데,  `pgroup_lock`으로 `growproc` 전체를 보호해 오염을 방지했습니다.

```c
int
growproc(int n)
{
  uint sz;
  struct proc* pgmaster = myproc()->pgroup_master;
  acquire(&pgmaster->pgroup_lock);
  sz = pgmaster->sz;
  if (n > 0)
  {
    if ((sz = allocuvm(pgmaster->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  else if (n < 0)
  {
    if ((sz = deallocuvm(pgmaster->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  pgmaster->sz = sz;

  release(&pgmaster->pgroup_lock);
  return 0;
}
```

### pipe

`pipe`는 내부적으로 `pipealloc`과 `fdalloc`을 호출합니다.  
`pipealloc`은 xv6 내에 존재하는 `ftable`에 file을 추가하고, pipe를 만들어줍니다. 이 과정은 이미 멀티프로세스 환경에서 잘 동작하고 있으므로 수정이 필요하지 않습니다.  
그 다음으로 `fdalloc`을 통해 file descriptor를 할당해주는데, `clone`에서 `ofile`와 `cwd`를 참조하게 하므로 `pipe` 역시 잘 동작한다 할 수 있습니다.  

### sleep

`sleep`은 `proc->pid`를 기반으로 동작합니다.  
제 구현에서 thread는 사실상 process와 동일하기 때문에 별도의 수정 없이도 `sleep`이 잘 동작하게 됩니다.  

## Interaction with the schedulers that you implemented in Project 1: MLFQ and Stride

`pgroup_master`만이 scheduling(MLFQ, Stride)의 대상이 되게 했으므로 MLFQ와 Stride 관련 코드에는 수정이 필요하지 않습니다.  
수정이 필요한 부분은 Timer Interrupt가 발생하는 부분입니다. 원래대로라면 1 tick마다 `yield`를 호출해 `scheduler`로 context switch 되어야 하지만, 이는 비효율적이므로 `pgroup_irq_trap`을 먼저 거치도록 했습니다.  

```c
if (myproc() && myproc()->state == RUNNING && tf->trapno == T_IRQ0 + IRQ_TIMER)
  pgroup_irq_trap();
```

`pgroup_irq_trap`은 `ptable.lock`을 `acquire` 하고, `pgroup_sched`를 호출합니다.  

```c
void
pgroup_irq_trap(void)
{
  acquire(&ptable.lock);
  myproc()->state = RUNNABLE;
  pgroup_sched();
  release(&ptable.lock);
}
```

`pgroup_sched`에서는 현재 실행 중인 process를 평가하고, 적절하게 스케줄링합니다.  
`pgroup_sched`의 규칙은 다음과 같습니다.  

1. single thread의 경우 기존과 동일하게 `yield`를 호출한다
2. process의 실행 시간이 time quantum를 초과하면 `yield`를 호출한다.
3. pgroup에 RUNNABLE 한 thread가 없다면 `yield`를 호출한다.
4. 이외의 경우에는 Round Robin(t=5)으로 RUNNABLE한 thread를 스케줄링한다

`pgroup_irq_trap`에서 이미 `ptable.lock`을 잡고 `myproc()->state`를 `RUNNABLE`로 하므로, `yield`를 호출할 필요 없이 그냥 `sched`를 호출해주기만 해도 됩니다.  

```c
// 1, 2번
// single thread이거나, time quantum을 넘어 scheduling이 필요할 경우
if (linked_list_is_empty(&pgmaster->pgroup) || isexhaustedprocess(pgmaster))
{
  pgmaster->schedule.yield = 1;
  sched();
  return;
}

// 3번
// pgroup에 runnable한 프로세스가 없을 경우
if (!target)
{
pgmaster->schedule.yield = 1;
sched();
return;
}
```

이외의 경우에는 `get_runnable`을 통해, `pgroup`에서 RUNNABLE 한 thread 하나를 선택합니다. 현재 실행 중인 thread부터 `pgroup`을 탐색하므로, Round Robin과 같은 동작을 합니다.  

```c
struct proc*
get_runnable(struct proc* p)
{
  for (struct linked_list* pos = p->pgroup.next; pos != &p->pgroup;
       pos                     = pos->next)
  {
    if (container_of(pos, struct proc, pgroup)->state == RUNNABLE)
    {
      return container_of(pos, struct proc, pgroup);
    }
  }

  if (p->state == RUNNABLE)
  {
    return p;
  }
  return 0;
}
```

Round Robin으로 선택된 thread는 `swtch_pgroup`을 통해 적은 비용으로 thread switch됩니다.  

```c
// pgroup 멤버들 사이의 swtch (light)
void
swtch_pgroup(struct proc* old_lwp, struct proc* new_lwp)
{
  if (new_lwp->state != RUNNABLE)
  {
    panic("invalid new_lwp");
  }
  if (new_lwp == 0)
  {
    panic("swtch_pgroup: no process");
  }

  if (new_lwp->kstack == 0)
  {
    panic("swtch_pgroup: no kstack");
  }

  new_lwp->state = RUNNING;

  // kstack만 전환하면 됨
  pushcli();
  mycpu()->ts.esp0 = (uint)new_lwp->kstack + KSTACKSIZE;
  mycpu()->proc    = new_lwp;
  popcli();

  int intena = mycpu()->intena;
  swtch(&(old_lwp->context), new_lwp->context);
  mycpu()->intena = intena;
}
```