# Milestone 2

> Carefully read the project2 specifications. Review lectures related to your project and write down your understanding on your wiki.
> 1. Process / Thread
> * Briefly explain about Process and Thread.
> * Briefly explain about context switching in both sides.
> 2. POSIX thread : Briefly explain about the pthread library.
> * int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *),void *arg);
> * int pthread_join(pthread_t thread, void **ret_val);
> * void pthread_exit(void *ret_val);
> 3. Design Basic LWP Operations for xv6
> * Write down your understanding of milestone 2.
> * Write a rough design for Milestone 2.

## 1. Process / Thread

### Briefly explain about Process and Thread

Process: 자원 관리의 단위  
Thread: 실행 흐름 관리의 단위  
Process는 각자 고유한 자원(Code, Stack, Heap 등)을 갖지만 Thread는 고유한 Stack(실행 흐름 관리에 필수적)만을 갖고 나머지는 Process가 가진 자원을 공유합니다.  

### Briefly explain about context switching in both sides

1. Process
    * TSS 전체의 switch가 필요 (switchuvm)
    * cr3의 switch가 필요 (switchuvm)
    * saved register의 switch가 필요 (swtch)
2. Thread
    * 모든 자원을 공유하므로, TSS의 esp0만 switch 하면 됨
    * page table 역시 공유하므로 cr3의 switch가 필요 없음
    * saved register의 switch가 필요 (swtch)

## 2. POSIX thread

### pthread_create

```c
int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *),void *arg)
```

`start_routin(arg)`를 호출하며 시작되는 새로운 쓰레드를 생성합니다.  
성공할 경우 `pthread_t *thread`를 초기화 하며 0을 반환하고, 실패할 경우 에러 코드를 반환합니다.

### ptrhead_join

```c
int pthread_join(pthread_t thread, void **ret_val)
```

`pthread_t thread`에 해당하는 쓰레드가 종료될 때까지 대기합니다.  
해당 쓰레드가 종료되면, 쓰레드의 반환값(`void*`타입)이 `*ret_val`에 들어갑니다.

### pthread_exit

```c
void pthread_exit(void *ret_val)
```

현재 쓰레드를 `ret_val`을 반환하며 종료시킵니다.  

## 3. Design Basic LWP Operations for xv6

xv6에서 LWP 개념을 구현하는 방법으로는 크게 2가지가 있습니다  
만약 하나의 프로세스가 실행할 수 있는 최대 thread의 개수를 `NTHREAD`라 한다면,

1. LWP를 표현하기 위해 `TCB` 자료구조를 추가
    1. `TCB threads[NTHREAD]`를 `proc` 구조체에 넣는 방법
    2. 별도의 TCB table (`TCB ttable[NTHREAD * NPROC]`)을 만들고, `proc` 구조체에서 `tid`를 저장하도록 하는 방법
2. LWP를 부모 프로세스와 자원을 공유하는 별도의 process로 취급 (`clone`)

각 방법들의 장/단점을 정리하면,

1. LWP를 표현하기 위해 `TCB` 자료구조를 추가
    * 장점: 메모리를 아낄 수 있음
    * 단점: Thread에서 Thread를 생성하는 상황을 구현하기 어려움
    1. `TCB threads[NTHREAD]`를 `proc` 구조체에 넣는 방법
        * 장점: thread가 연속된 메모리에 위치하므로 thread context switch시 공간적 지역성 관점에서 유리함
        * 단점: `proc` 구조체가 커지므로, process context switch시 공간적 지역성 관점에서 항상 불리함
    2. 별도의 TCB table (`TCB ttable[NTHREAD * NPROC]`)을 만들고, `proc` 구조체에서 `tid`를 저장하도록 하는 방법
        * 장점/단점: 위 1-1과 반대
2. LWP를 부모 프로세스와 자원을 공유하는 별도의 process로 취급 (`clone`)
    * 장점
        * 기존 `proc` 구조체에 flag를 추가하는 정도로 기존 코드 (`wait`, `exit`, `fork`)를 재사용 할 수 있다
        * Thread에서 Thread를 생성하는 상황을 구현하기 쉽다 (이미 `fork`가 해당 기능을 제공)
    * 단점: TCB 보다 메모리 낭비가 심함

저는 개인적으로 2번 방법의 장점이 훨씬 많다고 생각하기 때문에, 2번 방법을 사용할 예정입니다  
2번 방법을 사용하기 위해 `LWP group`이라는 개념을 도입하도록 하겠습니다  
`LWP group`이 갖는 특성은 다음과 같습니다.

1. `fork`/`exec` syscall을 이용해 process가 생성될 때, 해당 process는 새로운 `LWP group`에 추가된다. 이후 해당 process를 `master process`라고 명명한다
2. `thread_create` syscall을 이용해 process가 생성될 때(LWP), 해당 process는 부모 프로세스가 속한 `LWP group`에 추가된다
3. `LWP group`만이 MLFQ/STRIDE 스케줄링의 대상이 된다
4. `LWP group` 내의 process들은 RR로 스케줄링 된다
5. `LWP group` 내의 process들의 pid는 `master process`의 pid와 같다
6. `master process`가 kill 되면 `LWP group` 내 process 전부 kill 된다
7. 모든 process는 고유한 id (lwpid)를 갖는다

위처럼 구현하면 process와 LWP를 동일하게 취급하면서도, 과제 명세대로 LWP를 구현할 수 있습니다

### thread_create

기존 `fork` syscall과 비슷한 기능을 갖는 `clone` syscall을 추가합니다  
`int clone(resource_t resource)`은 `resource` 플래그로 설정된 자원을 현재 프로세스와 공유하는 새로운 프로세스 (LWP)를 생성하는 syscall입니다. 기존 xv6의 `fork` syscall과 비슷합니다.  
즉, 수정 이후에 `thread_create` 함수와 `fork` 함수의 구현은 아래와 같이 됩니다.

```c
int fork(void) {
    return clone(RESOURCE_NONE);
}

int thread_create(thread_t * thread, void * (*start_routine)(vo
id *), void *arg) {
    int lwpid = clone(RESOURCE_ALL ^ RESOURCE_STACK);
    if (lwpid) {
        // parent
        return lwpid;
    }
    // child (LWP)
    void* ret = start_routine(arg);
    thread_exit(ret);
}
```

### thread_exit

기존 xv6에서는 `exit`로 `retval`을 넘기는 것이 불가능했습니다.  
`proc` 구조체에 `void* retval`을 추가하고, `wait`에서 해당 값을 읽게 하는 방법으로 `retval`을 넘길 수 있게 됩니다.  
이 방법을 이용하면 `thread_exit`와 `exit`를 구분하지 않아도 됩니다.

```c
void exit(void *retval = 0) {
    // ~~~
    if (p->pid == p->lwpid) {  // master process
        // close file, iput cwd...
    }
    p->retval = retval | ERROR_NONE;
    // ~~~
}

void thread_exit(void *retval) __attribute__((alias("exit")));
```

### thread_join

```c
int thread_join(thread_t thread, void **retval) {
    // lwpid로 process를 찾아 zombie인지 확인하고 sleep 하는 것을 반복
    if (WIFEXITED(p->retval)) {
        return -1;
    }
    *ret_val = WEXITSTATUS(p->retval);
    int lwpid = p->lwpid;

    // p를 ptable에서 제거 (UNUSED)

    return lwpid;
}

