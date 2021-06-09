# Milestone 1

## get_log_num

```c
int get_log_num(void)
{
  acquire(&log.lock);
  int ret = log.lh.n;
  release(&log.lock);
  return ret;
}
```

## sync

```c
int sync(void)
{
  acquire(&log.lock);
  int ret = sync_request();
  release(&log.lock);
  return ret;
}
```

sync는 단순히 `log.lock`을 걸고 `sync_request`를 호출합니다.  

```c
int sync_request(void)
{
  if (!log.sync_requested)
  {
    if (log.outstanding > 0)
    {
      log.sync_requested = 1;
    }
    else
    {
      release(&log.lock);
      commit();
      acquire(&log.lock);
      log.committing = 0;
      log.sync_requested = 0;
      wakeup(&log);
      return 0;
    }
  }
  return 0;
} 
```

`sync_request`는 아래에 설명해 놓은 두 가지 설계 원칙 중, 2번 원칙에 따라 만들어졌습니다.
거기에 추가로 sync를 호출한 프로세스가 실제 flush가 일어날 때까지 잠깐 `sleep` 하게 해, 2번 설계에서 발생하는 문제점을 제거했습니다.  

> sync는 commit된 transaction의 log/data만을 disk로 내려야 한다 (중요!)  
> 그렇다면 sync가 호출되었을 때, 실제로 log/data를 flush하는 시점은 언제인가?  
>
> 1. sync 호출 즉시
> 2. 현재 동작중인 transaction들이 commit된 이후
>
> sync를 "지금까지 commit된 transaction들을 disk로 내린다"라는 의미로 본다면, 1번 구현이 올바를 것입니다  
> 하지만 현재 xv6에는 COMMIT LOG가 존재하지 않으므로, 1번 방식으로 구현한다면. commit된 transaction의 log만을 log buffer에서 추출해 내는 로직의 추가 구현, 또는 COMMIT LOG의 구현과 recovery 로직의 수정이 필요하게 됩니다  
> 만약 sync를 "commit된 transaction들을 disk로 내려라(ASAP)"라는 의미로 본다면, 2번 구현 역시 허용할 수 있습니다. 이 구현에서 sync는 호출된 즉시 flush하지 않고, 현재 실행 중인(begin_op) 트랜잭션이 모두 commit(end_op)된 이후에 flush합니다. 구현은 sync가 호출되면 적절하게 플래그를 세워 놓았다가, log.outstanding == 0이 되는 순간 log/data의 flush를 진행하면 됩니다  
> 1번 구현에 비해 2번 구현이 좀 더 간단합니다. 하지만 2번 구현의 경우  sync를 호출했다 해서 log/data가 disk에 flush 되었다는 것을 보장받지 못하게 된다는 단점이 존재합니다.  
> 이는 일반적인 상황에서는 문제가 없지만, 특이한 경우를 가정한다면 문제가 발생합니다.  
> OS의 buffer, cache를 거치지 않고 바로 disk에 접근할 수 있는 함수 GET_HW_DATA가 있다고 가정합니다.  
>
> ```c
> write(f, "asd");
> sync();
> assert(GET_HW_DATA(f) == "asd");
> ```
>
> 위와 같은 느낌으로 코드가 작성된다면, 1번 구현의 경우 sync 호출 즉시 앞선 write의 내용이 disk에 반영되었음이 보장되므로, 문제가 발생하지 않습니다.  
> 하지만 2번 구현의 경우, 위와 같은 코드는 문제가 발생할 가능성이 매우 높습니다. 왜냐하면, OS에는 수많은 프로세스가 동작하고 있고, 이로 인해 sync 호출 당시에 아직 commit 되지 않은 트랜잭션이 존재할 가능성이 있기 때문입니다. (begin_op - end_op 블럭 사이에 context switch가 가능하므로)  
> 이 경우 다른 프로세스의 트랜잭션이 끝난 이후에야 log와 data의 flush가 발생하는데, flush 전에 GET_HW_DATA가 호출된다면 문제가 생깁니다.  
> 즉 어떻게 보면 1번 구현은 sync의 정의에 더 맞는 대신 구현 난이도와 성능을 어느 정도 포기하는 것이고, 2번 구현은 구현 난이도와 성능을 가져가는 대신에 sync의 활용도를 포기하는 거라고 볼 수 있겠습니다

## Evaluation items

### Write on buffer cache

이미 xv6의 모든 fs syscall들은 buffer cache를 사용하도록 되어 있습니댜.  

```c
// writei
for (tot = 0; tot < n; tot += m, off += m, src += m)
{
  bp = bread(ip->dev, bmap(ip, off / BSIZE));
  m  = min(n - tot, BSIZE - off % BSIZE);
  memmove(bp->data + off % BSIZE, src, m);
  log_write(bp);
  brelse(bp);
}
```

위와 같이  

1. bread: block number로 buffer cache속 데이터를 참조
2. bp->data를 수정
3. log_write: 로그 작성. 실제 disk write는 트랜잭션의 종료 이후에 발생 (WAL)
4. brelse: 참조 카운터를 줄임 (refcnt==0 -> MRU list에 추가)

네 과정을 통해 write onbuffer cache가 발생합니다. 이 부분은 따로 수정할 필요가 없습니다.  

수정이 필요한 부분은 `begin_op`, `end_op` 부분입니다.

```c
void
begin_op(void)
{
  acquire(&log.lock);
  while (1)
  {
    if (log.committing || log.sync_requested)
    {
      sleep(&log, &log.lock);
    }
    else if (log.lh.n + (log.outstanding + 1) * MAXOPBLOCKS > LOGSIZE)
    {
      sync_request();
      if (log.outstanding != 0)
      {
        sleep(&log, &log.lock);
      }
    }
    else
    {
      log.outstanding += 1;
      release(&log.lock);
      break;
    }
  }
}

```c
void
end_op(void)
{
  int do_commit = 0;

  acquire(&log.lock);
  log.outstanding -= 1;
  if (log.committing)
    panic("log.committing");
  if (log.outstanding == 0 && log.sync_requested)
  {
    do_commit      = 1;
    log.committing = 1;
  }
  else
  {
    wakeup(&log);
  }
  release(&log.lock);

  if (do_commit)
  {
    commit();
    acquire(&log.lock);
    log.committing = 0;
    log.sync_requested = 0;
    wakeup(&log);
    release(&log.lock);
  }
}
```

### Make data durable by sync call

```c
release(&log.lock);
commit();
acquire(&log.lock);
log.committing = 0;
log.sync_requested = 0;
wakeup(&log);
```

`sync`는 원본 xv6에 있는 commit 로직을 그대로 사용합니다.  

```c
static void
commit()
{
  if (log.lh.n > 0)
  {
    write_log();     // Write modified blocks from cache to log
    write_head();    // Write header to disk -- the real commit
    install_trans(); // Now install writes to home locations
    log.lh.n = 0;
    write_head(); // Erase the transaction from the log
  }
}
```

`commit` 함수는 메모리에 로그가 존재할 경우, WAL에 따라 로그를 작성하고, 데이터를 메모리에 작성하는 역할을 합니다. `commit`이 성공한 이후에는 모든 데이터와 로그가 disk에 저장되어 있음이 보장되므로, durable 관련으로 문제가 발생하지 않습니다.  
추가로, `commit`에서 데이터의 일관성 관련으로 문제가 발생할 만한 부분은 크게 세 곳입니다.  

1. `write_log`, `write_head`, `install_trans` crash
2. `bwrite` crash

#### `write_log`, `write_head`, `install_trans` crash

```c
static void
write_log(void)
{
  int tail;

  for (tail = 0; tail < log.lh.n; tail++)
  {
    struct buf* to   = bread(log.dev, log.start + tail + 1); // log block
    struct buf* from = bread(log.dev, log.lh.block[tail]);   // cache block
    memmove(to->data, from->data, BSIZE);
    bwrite(to); // write the log
    brelse(from);
    brelse(to);
  }
}
```

`write_log`는 메모리(`log.lh.block[tail]`)에 있는 로그를 디스크 블럭(`log.start + tail + 1`)에 반영하고, 해당 블럭을 disk에 `bwrite` 합니다.

```c
static void
write_head(void)
{
  struct buf* buf      = bread(log.dev, log.start);
  struct logheader* hb = (struct logheader*)(buf->data);
  int i;
  hb->n = log.lh.n;
  for (i = 0; i < log.lh.n; i++)
  {
    hb->block[i] = log.lh.block[i];
  }
  bwrite(buf);
  brelse(buf);
}
```

`write_head`는 로그 데이터가 저장된 블럭(`log.lh.block[i]`)을 로그 헤더 블럭(`buf->data`)에 반영하고, 해당 블럭을 disk에 `bwrite` 합니다.  

로그 헤더는 `write_log` 이후에 호출되는 `write_head`에서 수정됩니다. 즉, `write_log`, `write_head`에서 crash가 발생하면 로그 헤더가 disk에 반영되지 않게 되므로, 사실상 아무런 log가 작성되지 않은 것과 같습니다.  
따라서 `write_log`, `write_head` 중간에 crash가 발생하면 disk에 아무것도 반영되지 않았던 것과 동일하므로, 데이터의 일관성 관련 문제가 발생하지 않습니다.  
`install_trans`에서 crash가 발생한다 해도 이미 로그가 disk에 작성되어 있으므로(WAL), recovery를 통해 손상된 데이터를 복구할 수 있습니다. 따라서 이 부분 역시 일관성 관련 문제가 발생하지 않습니다.

#### `bwrite` crash

`bwrite`는 `bread(log.dev, log.start)`로 cache에 있는 `log.start`를 가져오고, 해당 `buf`에 순차적으로 `log.lh.block`의 내용을 복사합니다.  
이 과정은 memory에서 일어납니다. 리커버리의 대상은 disk 속 log이므로 이 과정에서 생기는 crash는 리커버리의 신뢰성에 영향을 주지 않습니다.  
이후, `bwrite`를 이용해 `buf`의 내용을 disk로 flush 합니다.  
`bwrite`는 `iderw`를 호출하고, `iderw`는 `idestart`를 호출합니다. 그리고 `idestart`가 바로 disk와 통신하는 기능을 가진 함수입니다.  
만약 `buf`의 내용을 disk로 flush 하는 도중, 그러니까 `idestart`에서 crash가 발생하는 경우에 일관성 관련 문제가 생길 가능성이 있습니다.  
하지만 이런 문제가 발생하지 않도록 설계되어 있을 거라 추측 가능합니다.  
`idestart`를 보면, interrup를 보내며 통신을 시작하고, 마지막에 `0x1f7` 포트로 `write_cmd`를 보낸 이후 `0x1f0` 포트로 시리얼 통신을 통해 데이터를 보냅니다.  
disk 역시 상위 계층의 구현과 상관 없이 자체적으로 ACID를 지켜야 할 것이므로, 이 과정은 일종의 트랜잭션으로 볼 수 있을 것입니다.  
즉, `idestart`에서 수행하는 일련의 통신 과정이 문제없이 진행되어야 실제 물리적 disk에 반영이 되도록 device level로 구현되어 있을 것입니다.  
이 경우 상위 계층인 OS에서는 하위 계층인 disk와의 통신 과정에서 생기는 crash를 처리할 필요가 없습니다.  

 

### Stress test (Exceed log space)

test_sync 테스트는 write를 한 파일당 30번씩, 총 4번 반복하는 테스트입니다.  
log space의 크기는 30이고, 트랜잭션 하나가 추가할 수 있는 log의 최대 개수가 10개이므로, log_num이 21일 때마다 sync가 발생해야 합니다.  
아래 테스트 결과를 보면, log_num이 21일 때마다 초기화 되는 것을 볼 수 있습니다.  

```shell
SeaBIOS (version 1.13.0-1ubuntu1.1)


iPXE (http://ipxe.org) 00:03.0 CA00 PCI2.10 PnP PMM+1FF8CA10+1FECCA10 CA00
                                                                               


Booting from Hard Disk..xv6...
cpu0: starting 0
sb: size 1000 nblocks 960 ninodes 200 nlog 30 logstart 2 inodestart 32 bmap start 39
init: starting sh
$ test_sync
testsync starting
write 0
log_num: 4 (0, 0)
log_num: 4 (0, 1)
log_num: 4 (0, 2)
log_num: 4 (0, 3)
log_num: 5 (0, 4)
log_num: 5 (0, 5)
log_num: 5 (0, 6)
log_num: 5 (0, 7)
log_num: 6 (0, 8)
log_num: 6 (0, 9)
log_num: 6 (0, 10)
log_num: 6 (0, 11)
log_num: 7 (0, 12)
log_num: 7 (0, 13)
log_num: 7 (0, 14)
log_num: 7 (0, 15)
log_num: 8 (0, 16)
log_num: 8 (0, 17)
log_num: 8 (0, 18)
log_num: 8 (0, 19)
log_num: 9 (0, 20)
log_num: 9 (0, 21)
log_num: 9 (0, 22)
log_num: 9 (0, 23)
log_num: 10 (0, 24)
log_num: 10 (0, 25)
log_num: 10 (0, 26)
log_num: 10 (0, 27)
log_num: 11 (0, 28)
log_num: 11 (0, 29)
write 1
log_num: 12 (1, 0)
log_num: 12 (1, 1)
log_num: 12 (1, 2)
log_num: 12 (1, 3)
log_num: 13 (1, 4)
log_num: 13 (1, 5)
log_num: 13 (1, 6)
log_num: 13 (1, 7)
log_num: 14 (1, 8)
log_num: 14 (1, 9)
log_num: 14 (1, 10)
log_num: 14 (1, 11)
log_num: 15 (1, 12)
log_num: 15 (1, 13)
log_num: 15 (1, 14)
log_num: 15 (1, 15)
log_num: 16 (1, 16)
log_num: 16 (1, 17)
log_num: 16 (1, 18)
log_num: 16 (1, 19)
log_num: 17 (1, 20)
log_num: 17 (1, 21)
log_num: 17 (1, 22)
log_num: 17 (1, 23)
log_num: 18 (1, 24)
log_num: 18 (1, 25)
log_num: 18 (1, 26)
log_num: 18 (1, 27)
log_num: 19 (1, 28)
log_num: 19 (1, 29)
write 2
log_num: 20 (2, 0)
log_num: 20 (2, 1)
log_num: 20 (2, 2)
log_num: 20 (2, 3)
log_num: 21 (2, 4)
log_num: 2 (2, 5)
log_num: 2 (2, 6)
log_num: 2 (2, 7)
log_num: 4 (2, 8)
log_num: 4 (2, 9)
log_num: 4 (2, 10)
log_num: 4 (2, 11)
log_num: 5 (2, 12)
log_num: 5 (2, 13)
log_num: 5 (2, 14)
log_num: 5 (2, 15)
log_num: 6 (2, 16)
log_num: 6 (2, 17)
log_num: 6 (2, 18)
log_num: 6 (2, 19)
log_num: 7 (2, 20)
log_num: 7 (2, 21)
log_num: 7 (2, 22)
log_num: 7 (2, 23)
log_num: 8 (2, 24)
log_num: 8 (2, 25)
log_num: 8 (2, 26)
log_num: 8 (2, 27)
log_num: 9 (2, 28)
log_num: 9 (2, 29)
write 3
log_num: 11 (3, 0)
log_num: 11 (3, 1)
log_num: 11 (3, 2)
log_num: 11 (3, 3)
log_num: 12 (3, 4)
log_num: 12 (3, 5)
log_num: 12 (3, 6)
log_num: 12 (3, 7)
log_num: 13 (3, 8)
log_num: 13 (3, 9)
log_num: 13 (3, 10)
log_num: 13 (3, 11)
log_num: 14 (3, 12)
log_num: 14 (3, 13)
log_num: 14 (3, 14)
log_num: 14 (3, 15)
log_num: 15 (3, 16)
log_num: 15 (3, 17)
log_num: 15 (3, 18)
log_num: 15 (3, 19)
log_num: 16 (3, 20)
log_num: 16 (3, 21)
log_num: 16 (3, 22)
log_num: 16 (3, 23)
log_num: 17 (3, 24)
log_num: 17 (3, 25)
log_num: 17 (3, 26)
log_num: 17 (3, 27)
log_num: 18 (3, 28)
log_num: 18 (3, 29)
$ test_sync
testsync starting
write 0
log_num: 19 (0, 0)
log_num: 19 (0, 1)
log_num: 19 (0, 2)
log_num: 19 (0, 3)
log_num: 20 (0, 4)
log_num: 20 (0, 5)
log_num: 20 (0, 6)
log_num: 20 (0, 7)
log_num: 21 (0, 8)
log_num: 1 (0, 9)
log_num: 1 (0, 10)
log_num: 1 (0, 11)
log_num: 2 (0, 12)
log_num: 2 (0, 13)
log_num: 2 (0, 14)
log_num: 2 (0, 15)
log_num: 3 (0, 16)
log_num: 3 (0, 17)
log_num: 3 (0, 18)
log_num: 3 (0, 19)
log_num: 4 (0, 20)
log_num: 4 (0, 21)
log_num: 4 (0, 22)
log_num: 4 (0, 23)
log_num: 5 (0, 24)
log_num: 5 (0, 25)
log_num: 5 (0, 26)
log_num: 5 (0, 27)
log_num: 6 (0, 28)
log_num: 6 (0, 29)
write 1
log_num: 7 (1, 0)
log_num: 7 (1, 1)
log_num: 7 (1, 2)
log_num: 7 (1, 3)
log_num: 8 (1, 4)
log_num: 8 (1, 5)
log_num: 8 (1, 6)
log_num: 8 (1, 7)
log_num: 9 (1, 8)
log_num: 9 (1, 9)
log_num: 9 (1, 10)
log_num: 9 (1, 11)
log_num: 10 (1, 12)
log_num: 10 (1, 13)
log_num: 10 (1, 14)
log_num: 10 (1, 15)
log_num: 11 (1, 16)
log_num: 11 (1, 17)
log_num: 11 (1, 18)
log_num: 11 (1, 19)
log_num: 12 (1, 20)
log_num: 12 (1, 21)
log_num: 12 (1, 22)
log_num: 12 (1, 23)
log_num: 13 (1, 24)
log_num: 13 (1, 25)
log_num: 13 (1, 26)
log_num: 13 (1, 27)
log_num: 14 (1, 28)
log_num: 14 (1, 29)
write 2
log_num: 15 (2, 0)
log_num: 15 (2, 1)
log_num: 15 (2, 2)
log_num: 15 (2, 3)
log_num: 16 (2, 4)
log_num: 16 (2, 5)
log_num: 16 (2, 6)
log_num: 16 (2, 7)
log_num: 17 (2, 8)
log_num: 17 (2, 9)
log_num: 17 (2, 10)
log_num: 17 (2, 11)
log_num: 18 (2, 12)
log_num: 18 (2, 13)
log_num: 18 (2, 14)
log_num: 18 (2, 15)
log_num: 19 (2, 16)
log_num: 19 (2, 17)
log_num: 19 (2, 18)
log_num: 19 (2, 19)
log_num: 20 (2, 20)
log_num: 20 (2, 21)
log_num: 20 (2, 22)
log_num: 20 (2, 23)
log_num: 21 (2, 24)
log_num: 1 (2, 25)
log_num: 1 (2, 26)
log_num: 1 (2, 27)
log_num: 2 (2, 28)
log_num: 2 (2, 29)
write 3
log_num: 3 (3, 0)
log_num: 3 (3, 1)
log_num: 3 (3, 2)
log_num: 3 (3, 3)
log_num: 4 (3, 4)
log_num: 4 (3, 5)
log_num: 4 (3, 6)
log_num: 4 (3, 7)
log_num: 5 (3, 8)
log_num: 5 (3, 9)
log_num: 5 (3, 10)
log_num: 5 (3, 11)
log_num: 6 (3, 12)
log_num: 6 (3, 13)
log_num: 6 (3, 14)
log_num: 6 (3, 15)
log_num: 7 (3, 16)
log_num: 7 (3, 17)
log_num: 7 (3, 18)
log_num: 7 (3, 19)
log_num: 8 (3, 20)
log_num: 8 (3, 21)
log_num: 8 (3, 22)
log_num: 8 (3, 23)
log_num: 9 (3, 24)
log_num: 9 (3, 25)
log_num: 9 (3, 26)
log_num: 9 (3, 27)
log_num: 10 (3, 28)
log_num: 10 (3, 29)
$ 
```
