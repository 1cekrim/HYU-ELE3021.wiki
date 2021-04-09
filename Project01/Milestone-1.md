# Milestone 1
> The First Milestone.  
> Design new scheduler with MLFQ and Stride on the abstraction
> level.  
> Follow steps below, because it should be implemented incrementally.  
> 1) First step: MLFQ
> - 3-level feedback queue
> - Each level of queue adopts Round Robin policy with different time quantum
> - Each queue has different time allotment
> - To prevent starvation, priority boost is required
> 2) Second step: Combine the stride scheduling algorithm with MLFQ
> - Make a system call (i.e. cpu share) that requests the portion of CPU and
> guarantees the calling process to be allocated that CPU time.
> - Total stride processes are able to get at most 80% of CPU time. Exception
> handling is needed for exceeding request.
> - The rest 20% of CPU time should run for the MLFQ scheduling which is the
> default scheduling in this project
> - Due Date: April 10

## MLFQ
| priority | time quantum | time allotment |
| ------ | ------ | ------ |
| highest | 1 tick | 5 ticks |
| middle | 2 ticks | 10 ticks |
| lowest | 4 ticks |  |

## Stride

## Combine the stride scheduling algorithm with MLFQ
과제 명세에 의해, MLFQ scheduler에 20% 이상의 CPU 사용률을 보장해 줘야 합니다.  

