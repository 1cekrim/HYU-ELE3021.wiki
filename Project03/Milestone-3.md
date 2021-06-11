# Milestone 3

## xv6 분석

### `filepwrite`/`fileread`

`pwrite`/`pread`는 `write`/`read`와 비슷한 동작을 합니다.  
`pwrite`/`pread`가 가진 차이점이라면, offset을 직접 지정한다는 점과 파일의 offset pointer를 변경하지 않는다는 점이 있습니다.  
즉, 위 차이점을 기반으로 `filewrite`/`fileread`의 로직을 조금 수정한 `filepwrite`/`filepread`를 만들면 됩니다.  

현재 xv6에서 두 함수는 아래와 같이 구현되어 있습니다.  

```c
// Read from file f.
int
fileread(struct file* f, char* addr, int n)
{
  int r;

  if (f->readable == 0)
    return -1;
  if (f->type == FD_PIPE)
    return piperead(f->pipe, addr, n);
  if (f->type == FD_INODE)
  {
    ilock(f->ip);
    if ((r = readi(f->ip, addr, f->off, n)) > 0)
      f->off += r;
    iunlock(f->ip);
    return r;
  }
  panic("fileread");
}

// PAGEBREAK!
// Write to file f.
int
filewrite(struct file* f, char* addr, int n)
{
  int r;

  if (f->writable == 0)
    return -1;
  if (f->type == FD_PIPE)
    return pipewrite(f->pipe, addr, n);
  if (f->type == FD_INODE)
  {
    int max = ((MAXOPBLOCKS - 1 - 1 - 2) / 2) * 512;
    int i   = 0;
    while (i < n)
    {
      int n1 = n - i;
      if (n1 > max)
        n1 = max;

      begin_op();
      ilock(f->ip);
      if ((r = writei(f->ip, addr + i, f->off, n1)) > 0)
        f->off += r;
      iunlock(f->ip);
      end_op();

      if (r < 0)
        break;
      if (r != n1)
        panic("short filewrite");
      i += r;
    }
    return i == n ? n : -1;
  }
  panic("filewrite");
}

int
fileread(struct file* f, char* addr, int n)
{
  int r;

  if (f->readable == 0)
    return -1;
  if (f->type == FD_PIPE)
    return piperead(f->pipe, addr, n);
  if (f->type == FD_INODE)
  {
    ilock(f->ip);
    if ((r = readi(f->ip, addr, f->off, n)) > 0)
      f->off += r;
    iunlock(f->ip);
    return r;
  }
  panic("fileread");
}
```

위 코드에서 수정이 필요한 부분은 아래와 같습니다.

```c
// filewrite
if ((r = writei(f->ip, addr + i, f->off, n1)) > 0)
  f->off += r;

// fileread
if ((r = readi(f->ip, addr, f->off, n)) > 0)
  f->off += r;
```

`f->off` 대신 파라미터로 받은 `off`를 넘기고, `f->off += r` 부분을 지워주면 딥니다.  

### `f->size`를 넘는 `offset`의 처리

`f->size`를 넘는 `offset`이 `pwrite`/`pread`의 파라미터로 들어올 수도 있습니다.  
이 상황을 처리하는 방법으로는 크게 3가지가 있습니다.  

1. 에러 발생 (현재 xv6)
2. `f->size`를 `offset`까지 증가시키고, 증가된 공간을 `bmap`으로 매핑
3. sparse file 방식으로 구현

실제 linux의 `pwrite`/`pread`가 동작하는 방식을 생각해 보면 3번 구현이 적절합니다.  
하지만 sparse file 기능이 필요하지 않은 현재 상황에서는, 2번 구현이 더 효율적입니다.  
의도적으로 sparse file을 생성하기 위해 `offset`을 파일 사이즈보다 크게 주는 상황을 제외한다면, `offset`이 파일 사이즈보다 커지는 상황은 보통 아래와 같은 코드에서 발생할 것입니다.  

```c
int i, ret;
for (i = 0; i < NUM; ++i)
    if (!(ret = fork()))
        break;
// parent
if (ret)
{
    for (i = 0; i < NUM; ++i)
        wait();
    return;
}

pwrite(fd, data, 1024, i * 1024);

```

위는 `NUM`개의 프로세스를 생성해, 각자 `i * 1024` offset에 1024바이트의 데이터를 `pwrite`하는 코드입니다.  
이 경우 `i` 값의 순서대로 프로세스가 실행된다는 보장이 없기 때문에, 파일 사이즈보다 `offset`이 더 커지는 상황이 발생할 가능성이 높습니다.  
2번 방법을 한다면, sparse file 구현으로 인한 오버헤드 없이 위와 같은 상황을 올바르게 처리할 수 있습니다.  
또한 xv6에서는 기본적으로 `balloc` 받은 공간을 0으로 초기화하는데, 이는 sparse file에서 hole을 `pread` 하려 시도했을 때 0이 읽혀야 한다는 조건을 충족시킵니다.  
따라서 기존 xv6의 `writei`/`readi`에서 `off > ip->size || off + n < off`일 시 `-1`을 반환하는 부분을 지우고, 2번 방법대로 구현하면 됩니다.  
