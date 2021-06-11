# Milestone 3

## xv6 분석

### `filepwrite`/`fileread`

`pwrite`/`pread`는 `write`/`read`와 비슷한 동작을 합니다.  
`pwrite`/`pread`가 가진 차이점이라면, offset을 직접 지정한다는 점과 파일의 offset pointer를 변경하지 않는다는 점이 있습니다.  
즉, 위 차이점을 기반으로 `filewrite`/`fileread`의 로직을 조금 수정한 `filepwrite`/`fileread`를 만들면 됩니다.  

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

## `filepwrite`/`filepread` 구현

위에서 설명했듯 `f->off` 대신 파라미터로 받은 `off`를 넘기고, `f->off += r` 부분을 지워줬습니다.

```c
// filepwrite
begin_op();
ilock(f->ip);
r = writei(f->ip, addr + i, off, n1);
iunlock(f->ip);
end_op();

// filepread
ilock(f->ip);
r = readi(f->ip, addr, off, n);
iunlock(f->ip);
```

## `f->size`를 넘는 `offset`의 처리 구현

위에서 설명했듯이, `f->size`를 넘는 `offset`이 `pwrite`의 파라미터로 들어올 경우, 파일의 크기를 `offset`까지 확장하게 했습니다.  

```c
if (off > ip->size || off + n < off)
{
  for (int idx = ip->size / BSIZE; idx < off / BSIZE; ++idx)
  {
    bmap(ip, idx);
  }
}
```

`bmap`을 호출해, `ip->size`가 포함된 블럭부터 `off`가 포함될 블럭까지, 블럭을 새로 생성해 줍니다.  

## tests

`pwrite`, `pread`를 테스트 하기 위해 `test_pwr`을 작성했습니다.

### pread test

```c
int data[DATASIZE];
for (int i = 0; i < DATASIZE; ++i)
{
  data[i] = i;
}

int fd = open("pwrtest", O_CREATE | O_RDWR);
write(fd, &data, sizeof(data));

for (int i = DATASIZE - 1; i >= 0; --i)
{
  int a;
  pread(fd, &a, sizeof(a), i * sizeof(int));
  printf(1, "%d ", a);
  if (i % 10 == 0)
      printf(1, "\n");
  if (i != a)
  {
    printf(1, "invalid read: %d != %d\n", i, a);
    exit();
  }
}
printf(1, "\npread test success\n");
```

`write`를 이용해 0~99 까지의 수를 `pwrtest` 파일에 넣고, 이를 `pread`를 이용해 역순으로 읽어오는 테스트입니다.  

```
$ test_pwr
99 98 97 96 95 94 93 92 91 90 
89 88 87 86 85 84 83 82 81 80 
79 78 77 76 75 74 73 72 71 70 
69 68 67 66 65 64 63 62 61 60 
59 58 57 56 55 54 53 52 51 50 
49 48 47 46 45 44 43 42 41 40 
39 38 37 36 35 34 33 32 31 30 
29 28 27 26 25 24 23 22 21 20 
19 18 17 16 15 14 13 12 11 10 
9 8 7 6 5 4 3 2 1 0 

pread test success
```

### pwrite test

```c
for (int i = 0; i < DATASIZE; i += 3)
{
  int a = -1;
  pwrite(fd, &a, sizeof(a), i * sizeof(int));
}

for (int i = 0; i < DATASIZE; ++i)
{
  int a;
  pread(fd, &a, sizeof(a), i * sizeof(int));
  printf(1, "%d ", a);
  if ((i + 1) % 10 == 0)
      printf(1, "\n");
  if (i % 3 == 0 && a != -1)
  {
    printf(1, "invalid read: %d != %d\n", i, a);
    exit();
  }
  else if (i % 3 != 0 && a != i)
  {
    printf(1, "invalid read: %d != %d\n", i, a);
    exit();
  }
}
printf(1, "\npwrite test success\n");
```

pread test에서 사용했던 파일에서, `pwrite`를 이용해 3의 배수에 위치한 값을만 -1로 바꾸고, 이를 `pread`로 읽어오며 값을 확인하는 테스트입니다.  

```
-1 1 2 -1 4 5 -1 7 8 -1 
10 11 -1 13 14 -1 16 17 -1 19 
20 -1 22 23 -1 25 26 -1 28 29 
-1 31 32 -1 34 35 -1 37 38 -1 
40 41 -1 43 44 -1 46 47 -1 49 
50 -1 52 53 -1 55 56 -1 58 59 
-1 61 62 -1 64 65 -1 67 68 -1 
70 71 -1 73 74 -1 76 77 -1 79 
80 -1 82 83 -1 85 86 -1 88 89 
-1 91 92 -1 94 95 -1 97 98 -1 

pwrite test success
```

### pwrite test2

```c
fd = open("pwrtest", O_CREATE | O_RDWR);
int c = -1;
if (write(fd, &c, sizeof(c)) == -1)
{
  printf(1, "write failure\n");
  exit();
}
c = -2;
if (pwrite(fd, &c, sizeof(c), (DATASIZE - 1) * sizeof(int)) == -1)
{
  printf(1, "pwrite failure\n");
  exit();
}

for (int i = 0; i < DATASIZE; ++i)
{
  int a;
  pread(fd, &a, sizeof(a), i * sizeof(int));
  printf(1, "%d ", a);
  if ((i + 1) % 10 == 0)
      printf(1, "\n");
  if (i == 0 && a != -1)
  {
    printf(1, "invalid read(%d): %d != %d\n", i, -1, a);
    exit();
  }
  else if (i == DATASIZE - 1 && a != -2)
  {
    printf(1, "invalid read(%d): %d != %d\n", i, -2, a);
    exit();
  }
  else if (i > 0 && i < DATASIZE - 1 && a != 0)
  {
    printf(1, "invalid read(%d): %d != %d\n", i, 0, a);
    exit();
  }
}
printf(1, "\npwrite test2 success\n");
```

4 바이트 크기의 파일을 만들고, 파일 크기를 넘어가는 offset에 `pwrite`를 해 정상적으로 파일 크기가 늘어나고 0으로 초기화되었는지 확인하는 테스트입니다.  

```
-1 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 -2 

pwrite test2 success
```