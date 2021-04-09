# Project01
Project2와 관련된 페이지를 모아놓은 페이지입니다.

## Milestone 1
> The First Milestone.  
> Design new scheduler with MLFQ and Stride on the abstraction
> level.  
> Follow steps below, because it should be implemented incrementally.  
> 1) First step: MLFQ
> - 3-level feedback queue
> - Each level of queue adopts Round Robin policy with different time quantum
> - Each queue has different time allotment
> - To prevent starvation, priority boost is required
> 2) Second step: Combine the stride scheduling algorithm with MLFQ
> - Make a system call (i.e. cpu_share) that requests the portion of CPU and
> guarantees the calling process to be allocated that CPU time.
> - Total stride processes are able to get at most 80% of CPU time. Exception
> handling is needed for exceeding request.
> - The rest 20% of CPU time should run for the MLFQ scheduling which is the
> default scheduling in this project
> - Due Date: April 10

[Milestone 1](Project01/Milestone 1) 문서를 참고하세요

## Milestone 2