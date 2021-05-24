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

### exit

### fork

### exec

### sbrk

### kill

### pipe

### sleep

## Interaction with the schedulers that you implemented in Project 1: MLFQ and Stride.