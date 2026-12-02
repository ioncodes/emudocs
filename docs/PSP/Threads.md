# Threads

The kernel runs user code in threads and schedules them by priority.

## Thread States

| State        | Meaning                                                                                  |
| ------------ | ---------------------------------------------------------------------------------------- |
| RUN          | The CPU is executing the thread. Only 1 thread is in this state at a time.               |
| READY        | The thread can run but waits because a thread of the same or higher priority is running. |
| WAIT         | The thread stopped itself until a condition is met, such as sleep.                       |
| DORMANT      | The thread has been created but not started.                                             |
| NON-EXISTENT | The thread has not been created yet or has already been deleted.                         |

A new thread starts out DORMANT and becomes READY when it is started. When a thread continues after WAIT, it resumes where it stopped with its program counter and registers restored.

## Scheduling

A smaller priority value means a higher priority. The highest priority thread that is READY runs. When a thread with a higher priority than the running thread becomes READY, for example because the condition it waited for is met, it preempts the running thread, which returns to READY. The running thread never gives way to a READY thread of the same or a lower priority.

READY threads of the same priority run in the order in which they became READY. A thread that leaves WAIT joins the end of its priority level, while a preempted thread keeps its place and runs again before the other READY threads of its priority.

## Stack

When the kernel creates a thread it fills the whole stack with `0xFF` bytes unless the creation attributes include `SCE_KERNEL_TH_NO_FILLSTACK` (`0x00100000`). The attribute `SCE_KERNEL_TH_CLEAR_STACK` (`0x00200000`) makes the kernel clear the stack to 0 when the thread is deleted. Some C runtimes read stack words before writing them and depend on this fill, so on a stack left at 0 their per-thread state lookup returns NULL.

## Per-Thread Area

The kernel reserves the top 256 bytes of every thread's stack as a per-thread area and starts the thread with `$k0` pointing to the start of that area, so the thread's own stack use begins below it. User mode library code reads the calling thread's ID and the bottom of its stack from this area without a system call, and the C runtime keeps its per-thread state there.

| Offset        | Size (bytes) | Description                                                                  |
| ------------- | ------------ | ---------------------------------------------------------------------------- |
| `0x04`        | 4            | Address of the C library's per-thread state, written by the startup code     |
| `0x40`-`0x7C` | 64           | Addresses of the thread's TLS memory blocks, 1 word per TLS memory pool slot |
| `0xC0`        | 4            | Thread ID                                                                    |
| `0xC8`        | 4            | Lowest address of the thread's stack                                         |

The C runtime's startup code initializes the C library state for the thread that runs the program's main function and stores its address at offset `0x04`. A thread's TLS memory block from a pool with ID `pool_id` is kept in slot `(pool_id >> 3) & 0xF`, and a NULL slot means the thread has not obtained a block from that pool yet. The remaining stack space of the running thread is `$sp` minus the word at offset `0xC8`.
