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

# Briefly explain about Process and Thread

Process: 자원 관리의 단위  
Thread: 실행 흐름 관리의 단위  
Process는 각자 고유한 자원(Code, Stack, Heap 등)을 갖지만 Thread는 고유한 Stack(실행 흐름 관리에 필수적)만을 갖고 나머지는 Process가 가진 자원을 공유합니다.  

# Briefly explain about context switching in both sides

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
