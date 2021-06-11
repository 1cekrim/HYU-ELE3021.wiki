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
