# Milestone 2

## xv6 분석

```c
#define NDIRECT   12
#define NINDIRECT (BSIZE / sizeof(uint))
#define MAXFILE   (NDIRECT + NINDIRECT)

// On-disk inode structure
struct dinode
{
  short type;              // File type
  short major;             // Major device number (T_DEV only)
  short minor;             // Minor device number (T_DEV only)
  short nlink;             // Number of links to inode in file system
  uint size;               // Size of file (bytes)
  uint addrs[NDIRECT + 1]; // Data block addresses
};
```

현재 xv6의 inode는 `NDIRECT(12)`개의 direct pointer와 `1`개의 indirect pointer로 data block addresses를 나타내고 있습니다. direct pointer로는 `12`개의 block을, indirect pointer로는 `NINDIRECT`개의 block을 나타낼 수 있습니다.
xv6에서 한 block의 크기는 `BSIZE(512)` 바이트 이므로, `NINDIRECT`는 `128` 입니다. 따라서 현재 xv6의 `inode`가 나타낼 수 있는 block의 수는 `140` 개이고, 파일의 최대 크기는 `140 * 512 = 70KB` 가 됩니다.  

doubly indirect와 triple indirect를 구현할 경우, 상수들과 `inode`의 구조를 아래와 같이 바꿔야 합니다.  

```c
#define FSIZE 400000

#define NDIRECT   10
#define NINDIRECT  (BSIZE / sizeof(uint))
#define NINDIRECT2 (NINDIRECT * NINDIRECT)
#define NINDIRECT3 (NINDIRECT * NINDIRECT * NINDIRECT)
#define MAXFILE    (NDIRECT + NINDIRECT + NINDIRECT2 + NINDIRECT3)

// On-disk inode structure
struct dinode
{
  short type;              // File type
  short major;             // Major device number (T_DEV only)
  short minor;             // Minor device number (T_DEV only)
  short nlink;             // Number of links to inode in file system
  uint size;               // Size of file (bytes)
  uint addrs[NDIRECT + 3]; // Data block addresses
};
```

이 경우 `inode`가 나타낼 수 있는 block의 수(`MAXFILE`)는 `10 + 128 + 16384 + 2097152 = 2113674`이고, 파일의 최대 크기는 `2113674 * 512 = 1.008 GB`로, 약 1GB가 됩니다.  

doubly indirect와 triple indirect를 구현하기 위해서는, 아래 두 함수의 구조를 변경해야 합니다.

```c
static uint bmap(struct inode* ip, uint bn)
static void itrunc(struct inode* ip)
```

`bmap`은 `ip`에서 `bn` 번 블록을 디스크와 매핑해 주는 함수입니다. bn의 크기에 따라 적절하게 direct, indirect를 구분해 `balloc` 합니다.  

```c
static uint
bmap(struct inode* ip, uint bn)
{
  uint addr, *a;
  struct buf* bp;

  if (bn < NDIRECT)
  {
    if ((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
  bn -= NDIRECT;

  if (bn < NINDIRECT)
  {
    // Load indirect block, allocating if necessary.
    if ((addr = ip->addrs[NDIRECT]) == 0)
      ip->addrs[NDIRECT] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a  = (uint*)bp->data;
    if ((addr = a[bn]) == 0)
    {
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }

  panic("bmap: out of range");
}
```

기존에 있는 로직을 참고해 `bn < NINDIRECT2`, `bn < NINDIRECT3`인 경우도 처리해 주기만 하면 됩니다.  

`itrunc`는 `inode`가 더는 사용되지 않을 때, `ip->addrs`의 디스크 참조를 `bfree` 하기 위해 사용되는 함수입니다.  

```c
static void
itrunc(struct inode* ip)
{
  int i, j;
  struct buf* bp;
  uint* a;

  for (i = 0; i < NDIRECT; i++)
  {
    if (ip->addrs[i])
    {
      bfree(ip->dev, ip->addrs[i]);
      ip->addrs[i] = 0;
    }
  }

  if (ip->addrs[NDIRECT])
  {
    bp = bread(ip->dev, ip->addrs[NDIRECT]);
    a  = (uint*)bp->data;
    for (j = 0; j < NINDIRECT; j++)
    {
      if (a[j])
        bfree(ip->dev, a[j]);
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT]);
    ip->addrs[NDIRECT] = 0;
  }

  ip->size = 0;
  iupdate(ip);
}
```

역시 `ip->addrs[NDIRECT + 1]`, `ip->addrs[NDIRECT + 2]`가 0이 아닌 경우를 처리해 주기만 하면 됩니다.

## bmap 구현

```c
static uint
bmap(struct inode* ip, uint bn)
{
  uint addr;

  if (bn < NDIRECT)
  {
    if ((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
  bn -= NDIRECT;

  if (bn < NINDIRECT)
  {
    // Load indirect block, allocating if necessary.
    if ((addr = ip->addrs[NDIRECT]) == 0)
      ip->addrs[NDIRECT] = addr = balloc(ip->dev);
    
    // Indirect Data Block
    addr = bmap_alloc(ip, addr, bn);
    return addr;
  }

  // bn이 doubly indirect 범위 내에 있을 경우
  if (bn < NINDIRECT2)
  {
    if ((addr = ip->addrs[NDIRECT + 1]) == 0)
      ip->addrs[NDIRECT + 1] = addr = balloc(ip->dev);

    // Blocks of Pointers
    addr = bmap_alloc(ip, addr, bn / NINDIRECT);
    // Double Indirect Data Block
    addr = bmap_alloc(ip, addr, bn % NINDIRECT);
    return addr;
  }

  // bn이 triple indirect 범위 내에 있을 경우
  if (bn < NINDIRECT3)
  {
    if ((addr = ip->addrs[NDIRECT + 2]) == 0)
      ip->addrs[NDIRECT + 2] = addr = balloc(ip->dev);

    // Blocks of Pointers 1
    addr = bmap_alloc(ip, addr, bn / NINDIRECT2);
    bn %= NINDIRECT2;

    // Blocks of Pointers 2
    addr = bmap_alloc(ip, addr, bn / NINDIRECT);
    // Triple Indirect Data Block
    addr = bmap_alloc(ip, addr, bn % NINDIRECT);
    return addr;
  }

  panic("bmap: out of range");
}
```

`bn`이 `NDIRECT` 보다 작을 경우, direct pointer만으로 나타낼 수 있습니다. 만약 `bn`이 `NDIRECT` 이상이라면, indirect pointer를 사용해야 합니다.  
`bn`의 범위에 따라, `ip->addrs`가 아래와 같이 선택됩니다.

```c
ip->addrs[0];           
ip->addrs[NDIRECT - 1]; // [0, NDIRECT) :            direct pointer
ip->addrs[NDIRECT];     // [NDIRECT, NINDIRECT):     single indirect pointer
ip->addrs[NDIRECT + 1]; // [NINDIRECT, NINDIRECT2):  doubly indirect pointer
ip->addrs[NDIRECT + 2]; // [NINDIRECT2, NINDIRECT3): triple indirect pointer
```

구현을 간결하게 나타내기 위해 `bmap_alloc` 함수를 추가했습니다.  
`addr`이 가리키는 indirect pointer table의 `index` 위치에 새로운 블럭을 할당받는 함수입니다.  

```c
static uint
bmap_alloc(struct inode* ip, uint addr, uint index)
{
  struct buf* bp = bread(ip->dev, addr);
  uint* a = (uint*)bp->data;
  if ((addr = a[index]) == 0)
  {
    a[index] = addr = balloc(ip->dev);
    log_write(bp);
  }
  brelse(bp);
  return addr;
}
```

### single indirect pointer

```c
if (bn < NINDIRECT)
{
  // Load indirect block, allocating if necessary.
  if ((addr = ip->addrs[NDIRECT]) == 0)
    ip->addrs[NDIRECT] = addr = balloc(ip->dev);
  
  // Indirect Data Block
  addr = bmap_alloc(ip, addr, bn);
  return addr;
}
```

single indirect pointer에서는, `ip->addrs[NDIRECT]`가 가리키는 테이블에 바로 `bmap_alloc` 하면 됩니다. 기존 xv6와 같은 동작을 합니다.

### doubly indirect pointer

```c
// bn이 doubly indirect 범위 내에 있을 경우
if (bn < NINDIRECT2)
{
  if ((addr = ip->addrs[NDIRECT + 1]) == 0)
    ip->addrs[NDIRECT + 1] = addr = balloc(ip->dev);

  // Blocks of Pointers
  addr = bmap_alloc(ip, addr, bn / NINDIRECT);
  // Double Indirect Data Block
  addr = bmap_alloc(ip, addr, bn % NINDIRECT);
  return addr;
}
```

doubly indirect pointer에서는 inode pointer structure의 정의에 따라, `bn / NINDIRECT`로 두번째 테이블이 위치할 주소를 정하고, `bn % NINDIRECT`로 data block의 위치를 정하면 됩니다.  

### triple indirect pointer

```c
if (bn < NINDIRECT3)
{
  if ((addr = ip->addrs[NDIRECT + 2]) == 0)
    ip->addrs[NDIRECT + 2] = addr = balloc(ip->dev);

  // Blocks of Pointers 1
  addr = bmap_alloc(ip, addr, bn / NINDIRECT2);
  bn %= NINDIRECT2;

  // Blocks of Pointers 2
  addr = bmap_alloc(ip, addr, bn / NINDIRECT);
  // Triple Indirect Data Block
  addr = bmap_alloc(ip, addr, bn % NINDIRECT);
  return addr;
}
```

triple indirect pointer에서는 inode pointer structure의 정의에 따라, `bn / NINDIRECT2`로 두번째 테이블이 위치할 주소를 정하고, `(bn % NINDIRECT2) / NINDIRECT`로 세번째 테이블이 위치할 주소를 정한 다음, `(bn % NINDIRECT2) % NINDIRECT`로 data block의 위치를 정하면 됩니다.

## itrunc 구현

```c
static void
itrunc(struct inode* ip)
{
  int i;

  for (i = 0; i < NDIRECT; i++)
  {
    if (ip->addrs[i])
    {
      bfree(ip->dev, ip->addrs[i]);
      ip->addrs[i] = 0;
    }
  }

  for (i = 0; i < 3; ++i)
  {
    if (ip->addrs[NDIRECT + i])
    {
      itrunc_free(ip, ip->addrs[NDIRECT + i], i);
      ip->addrs[NDIRECT + i] = 0;
    }
  }

  ip->size = 0;
  iupdate(ip);
}
```

`itrunc`에서는 direct pointers를 해제한 다음, indirect pointers를 해제합니다.  
indirect pointers가 해제될 때, leaf node인 data blocks부터 차례로 해제해야 합니다. 이를 위해 재귀 함수인 `itrunc_free`를 추가했습니다.  

```c
static void
itrunc_free(struct inode* ip, uint addr, int depth)
{
  struct buf* bp = bread(ip->dev, addr);
  uint* a = (uint*)bp->data;

  // leaf
  if (depth == 0)
  {
    for (int i = 0; i < NINDIRECT; ++i)
    {
      if (a[i])
      {
        bfree(ip->dev, a[i]);
      }
    }
  }
  else
  {
    for (int i = 0; i < NINDIRECT; ++i)
    {
      if (a[i])
      {
        itrunc_free(ip, a[i], depth - 1);
        a[i] = 0;
      }
    }
  }
  
  brelse(bp);
  bfree(ip->dev, addr);
}
```

`depth`가 0일 때는 data blocks를 `bfree` 하고, 0이 아닐 때는 `itrunc_free`를 재귀 호출하도록 했습니다.  

## tests

xv6에서 기본적으로 제공하는 `usertests`를 조금 수정해서 테스트를 진행했습니다.  

```c
void
writetest1(void)
{
  int i, fd, n;

  // 8 MB
  int filesize = 1024 * 1024 * 16 / BSIZE;

  printf(stdout, "big files test\n");

  fd = open("big", O_CREATE | O_RDWR);
  if (fd < 0)
  {
    printf(stdout, "error: creat big failed!\n");
    exit();
  }

  for (i = 0; i < filesize; i++)
  {
    ((int*)buf)[0] = i;
    if (write(fd, buf, 512) != 512)
    {
      printf(stdout, "error: write big file failed\n", i);
      exit();
    }
  }

  close(fd);

  // file info test
  struct stat st;
  stat("big", &st);
  if (st.size != filesize * BSIZE)
  {
    printf(stdout, "error: big file size failed. (%d != %d)\n", st.size, filesize * BSIZE);
    exit();
  }

  fd = open("big", O_RDONLY);
  if (fd < 0)
  {
    printf(stdout, "error: open big failed!\n");
    exit();
  }

  n = 0;
  for (;;)
  {
    i = read(fd, buf, 512);
    if (i == 0)
    {
      if (n == filesize - 1)
      {
        printf(stdout, "read only %d blocks from big", n);
        exit();
      }
      break;
    }
    else if (i != 512)
    {
      printf(stdout, "read failed %d\n", i);
      exit();
    }
    if (((int*)buf)[0] != n)
    {
      printf(stdout, "read content of block %d is %d\n", n, ((int*)buf)[0]);
      exit();
    }
    n++;
  }
  close(fd);
  if (unlink("big") < 0)
  {
    printf(stdout, "unlink big failed\n");
    exit();
  }
  printf(stdout, "big files ok\n");
}
```

기존 테스트에서는 `MAXFILE` 크기의 파일을 생성하는 것으로 되어있었지만, 이번 Milestone 2를 진행한 이후에 `MAXFILE`은 1GB 크기 파일을 의미하게 바뀌어, 정상적으로 테스트를 진행할 수 없었습니다.  
파일 크기가 4MB 이상이면 triple indirect pointer를 테스트 할 수 있으므로, 적절하게 8MB 정도 파일을 생성해서 테스트하도록 했습니다.
