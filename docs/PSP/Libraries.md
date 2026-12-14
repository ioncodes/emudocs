# Library Functions

Programs import firmware functions by library name and NID as described in [Executables](Executables.md#import-table). Arguments and results are listed in the order of the C prototype.

## ThreadManForUser

| NID          | Function                        | Arguments                                                                | Result                                         |
| ------------ | ------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------- |
| `0x446D8DE6` | `sceKernelCreateThread`         | `name`, `entry`, `init_priority`, `stack_size`, `attributes`, `option`   | Thread ID                                      |
| `0xF475845D` | `sceKernelStartThread`          | `thread_id`, `argument_size`, `argument_block`                           | 0                                              |
| `0x809CE29B` | `sceKernelExitDeleteThread`     | `exit_status`                                                            | Does not return                                |
| `0xAA73C935` | `sceKernelExitThread`           | `exit_status`                                                            | Does not return                                |
| `0x9FA03CD3` | `sceKernelDeleteThread`         | `thread_id`                                                              | 0                                              |
| `0x3B183E26` | `sceKernelGetThreadExitStatus`  | `thread_id`                                                              | Exit status                                    |
| `0x71BC9871` | `sceKernelChangeThreadPriority` | `thread_id`, `priority`                                                  | 0                                              |
| `0x82826F70` | `sceKernelSleepThreadCB`        | none                                                                     | 0 once the thread is woken up                  |
| `0xCEADEB47` | `sceKernelDelayThread`          | `usec`                                                                   | 0 once the delay has elapsed                   |
| `0x293B45B8` | `sceKernelGetThreadId`          | none                                                                     | Thread ID                                      |
| `0x17C1684E` | `sceKernelReferThreadStatus`    | `thread_id`, `info`                                                      | 0                                              |
| `0xE81CAF8F` | `sceKernelCreateCallback`       | `name`, `function`, `common`                                             | Callback ID                                    |
| `0x19CFF145` | `sceKernelCreateLwMutex`        | `work`, `name`, `attributes`, `init_count`, `option`                     | 0                                              |
| `0x60107536` | `sceKernelDeleteLwMutex`        | `work`                                                                   | 0                                              |
| `0xD6DA4BA1` | `sceKernelCreateSema`           | `name`, `attributes`, `init_count`, `max_count`, `option`                | Semaphore ID                                   |
| `0x4E3A1105` | `sceKernelWaitSema`             | `semaphore_id`, `need_count`, `timeout`                                  | 0                                              |
| `0x3F53E640` | `sceKernelSignalSema`           | `semaphore_id`, `signal_count`                                           | 0                                              |
| `0x55C20A00` | `sceKernelCreateEventFlag`      | `name`, `attributes`, `init_pattern`, `option`                           | Event flag ID                                  |
| `0xEF9E4C70` | `sceKernelDeleteEventFlag`      | `event_flag_id`                                                          | 0                                              |
| `0x1FB15A32` | `sceKernelSetEventFlag`         | `event_flag_id`, `bit_pattern`                                           | 0                                              |
| `0x812346E4` | `sceKernelClearEventFlag`       | `event_flag_id`, `bit_pattern`                                           | 0                                              |
| `0x402FCF22` | `sceKernelWaitEventFlag`        | `event_flag_id`, `bit_pattern`, `wait_mode`, `result_pattern`, `timeout` | 0 once the condition is met                    |
| `0x328C546A` | `sceKernelWaitEventFlagCB`      | `event_flag_id`, `bit_pattern`, `wait_mode`, `result_pattern`, `timeout` | 0 once the condition is met                    |
| `0x30FD48F0` | `sceKernelPollEventFlag`        | `event_flag_id`, `bit_pattern`, `wait_mode`, `result_pattern`            | 0, or `0x800201AF` if the condition is not met |

### sceKernelCreateThread

`sceKernelCreateThread` creates a thread in the DORMANT state (see [Threads](Threads.md#thread-states)) with `init_priority` as its priority and allocates a stack of `stack_size` bytes. `entry` is the function the thread runs. The thread ends when `entry` returns and the return value becomes its exit status.

### sceKernelStartThread

`sceKernelStartThread` makes a DORMANT thread READY. It copies `argument_size` bytes from `argument_block` onto the thread's stack and calls `entry` with `argument_size` as the 1st argument and the address of the copy as the 2nd.

### sceKernelExitDeleteThread

`sceKernelExitDeleteThread` ends the calling thread and deletes it immediately.

### sceKernelExitThread

`sceKernelExitThread` ends the calling thread, which becomes DORMANT with `exit_status` as its exit status. A negative exit status is replaced by `SCE_KERNEL_ERROR_ILLEGAL_ARGUMENT` (`0x800200D2`). Resources the thread acquired, such as memory blocks and semaphores, stay allocated, while a mutex the thread still holds is unlocked. The thread keeps its exit status until it is started again or deleted. Starting it again resets its priority and other settings to the values it was created with.

### sceKernelDeleteThread

`sceKernelDeleteThread` deletes the DORMANT thread `thread_id` and frees its stack. It returns `SCE_KERNEL_ERROR_NOT_DORMANT` (`0x800201A4`) for a thread in any other state, including the calling thread. An unknown ID returns `SCE_KERNEL_ERROR_UNKNOWN_THID` (`0x80020198`).

### sceKernelGetThreadExitStatus

`sceKernelGetThreadExitStatus` returns the exit status of `thread_id`, which is either the value its entry function returned or the value it passed to `sceKernelExitThread`. A thread that ended through `sceKernelExitDeleteThread` no longer exists, so its exit status cannot be read.

| Value        | Name                                 | Condition                                            |
| ------------ | ------------------------------------ | ---------------------------------------------------- |
| `0x80020198` | `SCE_KERNEL_ERROR_UNKNOWN_THID`      | No thread has the ID `thread_id`                     |
| `0x800201A2` | `SCE_KERNEL_ERROR_DORMANT`           | The thread has not been started since it was created |
| `0x800201A4` | `SCE_KERNEL_ERROR_NOT_DORMANT`       | The thread has not ended yet                         |
| `0x800201AC` | `SCE_KERNEL_ERROR_THREAD_TERMINATED` | Another thread forcibly terminated the thread        |
| `0x800200D2` | `SCE_KERNEL_ERROR_ILLEGAL_ARGUMENT`  | The thread ended with a negative exit status         |

### sceKernelChangeThreadPriority

`sceKernelChangeThreadPriority` sets the priority of `thread_id` to `priority`, and a `thread_id` of 0 selects the calling thread. The new priority takes effect immediately (see [Scheduling](Threads.md#scheduling)). Lowering the calling thread's priority below that of a READY thread lets that thread run at once, and every later wakeup preempts or not according to the new value.

### sceKernelSleepThreadCB

`sceKernelSleepThreadCB` puts the calling thread into WAIT until another thread wakes it up.

### sceKernelDelayThread

`sceKernelDelayThread` puts the calling thread into WAIT for `usec` microseconds and makes it READY again once that time has elapsed. A delay of 100 microseconds or less lasts approximately 100 microseconds. When several delayed threads are due to wake up within 200 microseconds of each other, the kernel releases them together at the latest of their wake-up times.

### sceKernelGetThreadId

`sceKernelGetThreadId` returns the thread ID of the calling thread.

### sceKernelReferThreadStatus

`sceKernelReferThreadStatus` writes the status of `thread_id` (or the calling thread when `thread_id` is 0) into the structure at `info`. The caller must set the structure's `size` field to its byte size before calling.

### sceKernelCreateCallback

`sceKernelCreateCallback` creates a callback owned by the calling thread from `function` and `common` and returns its ID.

### sceKernelCreateLwMutex

`sceKernelCreateLwMutex` initializes a lightweight mutex in the caller-supplied work area at `work` with an initial lock count of `init_count`. When `init_count` is positive the calling thread owns the mutex immediately. When `init_count` is 0 the mutex starts unlocked.

### sceKernelDeleteLwMutex

`sceKernelDeleteLwMutex` deletes the lightweight mutex at `work`. Any threads waiting on it are woken with an error.

### sceKernelCreateSema

`sceKernelCreateSema` creates a semaphore with initial count `init_count` and maximum count `max_count` and returns its ID.

### sceKernelWaitSema

`sceKernelWaitSema` waits until `need_count` resources can be acquired from `semaphore_id`. When `timeout` is non-null it points to a maximum wait time in microseconds that is updated with the remaining time on return. A null `timeout` waits indefinitely.

### sceKernelSignalSema

`sceKernelSignalSema` adds `signal_count` resources to `semaphore_id`. If adding them would exceed the semaphore's maximum count, the count stays unchanged and an error is returned.

### sceKernelCreateEventFlag

`sceKernelCreateEventFlag` creates a 32 bit event flag holding `init_pattern` and returns its ID. With bit 9 (`0x200`) of `attributes` set several threads may wait on the flag at once. With it clear only 1 thread may wait, and a 2nd wait fails with `SCE_KERNEL_ERROR_EVF_MULTI` (`0x800201B0`).

### sceKernelDeleteEventFlag

`sceKernelDeleteEventFlag` deletes the event flag. Threads waiting on it leave the wait with `SCE_KERNEL_ERROR_WAIT_DELETE` (`0x800201B5`).

### sceKernelSetEventFlag

`sceKernelSetEventFlag` ORs `bit_pattern` into the flag and then releases every waiting thread whose condition the new value meets. A released thread applies its own clear mode before the next waiter is checked, so clearing by one waiter can leave a later waiter waiting.

### sceKernelClearEventFlag

`sceKernelClearEventFlag` ANDs the flag with `bit_pattern`, so the bits to keep are passed as 1 and the bits to clear as 0. It never releases a waiting thread.

### sceKernelWaitEventFlag

`sceKernelWaitEventFlag` returns at once if the flag already meets the condition given by `bit_pattern` and `wait_mode`, and otherwise puts the calling thread into the WAITING state until [`sceKernelSetEventFlag`](#scekernelseteventflag) makes the condition true.

| Bits | Name      | Description                                                                 |
| ---- | --------- | --------------------------------------------------------------------------- |
| 0    | OR        | 0 waits until all bits of `bit_pattern` are set, 1 until any of them is set |
| 4    | CLEAR_ALL | Clears the whole flag when the condition is met                             |
| 5    | CLEAR_PAT | Clears the bits of `bit_pattern` when the condition is met                  |

When the condition is met and `result_pattern` is not NULL, the flag value from before the clear is written to it. When the wait ends for another reason, such as deletion or a timeout, the value at that moment is written instead. A non-NULL `timeout` points to a maximum wait time in microseconds that is updated with the remaining time on return. When it runs out the value becomes 0 and the call returns `SCE_KERNEL_ERROR_WAIT_TIMEOUT` (`0x800201A8`). A NULL `timeout` waits indefinitely.

### sceKernelWaitEventFlagCB

`sceKernelWaitEventFlagCB` behaves like [`sceKernelWaitEventFlag`](#scekernelwaiteventflag) and also runs callbacks notified to the thread while it waits. After a callback returns, the thread goes back to waiting.

### sceKernelPollEventFlag

`sceKernelPollEventFlag` checks and clears like [`sceKernelWaitEventFlag`](#scekernelwaiteventflag) but never waits. If the condition is not met it returns `SCE_KERNEL_ERROR_EVF_COND` (`0x800201AF`) and still writes the current flag value to `result_pattern`.

## Kernel_Library

| NID          | Function                 | Arguments                       | Result |
| ------------ | ------------------------ | ------------------------------- | ------ |
| `0xBEA46419` | `sceKernelLockLwMutex`   | `work`, `lock_count`, `timeout` | 0      |
| `0x15B6446B` | `sceKernelUnlockLwMutex` | `work`, `unlock_count`          | 0      |

### sceKernelLockLwMutex

`sceKernelLockLwMutex` acquires the lightweight mutex at `work` and increases its lock count by `lock_count`. When `timeout` is non-null it points to a maximum wait time in microseconds that is updated with the remaining time on return. A null `timeout` waits indefinitely.

### sceKernelUnlockLwMutex

`sceKernelUnlockLwMutex` decreases the lock count of the lightweight mutex at `work` by `unlock_count` and releases the mutex when the count reaches 0. If the count would go negative, it stays unchanged and an error is returned.

## SysMemUserForUser

| NID          | Function                        | Arguments                                         | Result                                     |
| ------------ | ------------------------------- | ------------------------------------------------- | ------------------------------------------ |
| `0x237DBD4F` | `sceKernelAllocPartitionMemory` | `partition_id`, `name`, `type`, `size`, `address` | Memory block ID                            |
| `0xB6D61D02` | `sceKernelFreePartitionMemory`  | `block_id`                                        | 0                                          |
| `0x9D9A5BA1` | `sceKernelGetBlockHeadAddr`     | `block_id`                                        | Start address of the block or 0 on failure |
| `0xA291F107` | `sceKernelMaxFreeMemSize`       | none                                              | Size of the largest free block in bytes    |

### sceKernelAllocPartitionMemory

`sceKernelAllocPartitionMemory` allocates a block of `size` bytes from partition `partition_id` (partition 2 is user memory) and returns its block ID. `type` selects placement - 0 allocates from the low end, 1 from the high end, 2 at the fixed `address`, 3 from the low end aligned to `address` and 4 from the high end aligned to `address`.

### sceKernelFreePartitionMemory

`sceKernelFreePartitionMemory` frees the memory block identified by `block_id`.

### sceKernelGetBlockHeadAddr

`sceKernelGetBlockHeadAddr` returns the start address of the memory block identified by `block_id` or 0 when the ID is invalid or has already been freed.

### sceKernelMaxFreeMemSize

`sceKernelMaxFreeMemSize` returns the size in bytes of the largest contiguous free region in the user allocatable memory area.

## IoFileMgrForUser

| NID          | Function            | Arguments                                                           | Result                              |
| ------------ | ------------------- | ------------------------------------------------------------------- | ----------------------------------- |
| `0x109F50BC` | `sceIoOpen`         | `filename`, `flags`, `mode`                                         | File descriptor                     |
| `0x27EB27B8` | `sceIoLseek`        | `fd`, `offset`, `whence`                                            | New byte offset from start of file  |
| `0x42EC03AC` | `sceIoWrite`        | `fd`, `data`, `size`                                                | Number of bytes written             |
| `0x54F5FB11` | `sceIoDevctl`       | `device`, `command`, `input`, `input_size`, `output`, `output_size` | Driver-dependent non-negative value |
| `0x55F4717D` | `sceIoChdir`        | `dirname`                                                           | 0                                   |
| `0x68963324` | `sceIoLseek32`      | `fd`, `offset`, `whence`                                            | New byte offset from start of file  |
| `0x6A638D83` | `sceIoRead`         | `fd`, `buffer`, `size`                                              | Number of bytes read                |
| `0x810C4BC3` | `sceIoClose`        | `fd`                                                                | 0                                   |
| `0xB29DDF9C` | `sceIoDopen`        | `dirname`                                                           | Directory descriptor                |
| `0xEB092469` | `sceIoDclose`       | `fd`                                                                | 0                                   |
| `0xACE946E8` | `sceIoGetstat`      | `name`, `status`                                                    | 0                                   |
| `0x89AA9906` | `sceIoOpenAsync`    | `filename`, `flags`, `mode`                                         | File descriptor                     |
| `0xFF5940B6` | `sceIoCloseAsync`   | `fd`                                                                | 0                                   |
| `0xA0B5A7C2` | `sceIoReadAsync`    | `fd`, `buffer`, `size`                                              | 0                                   |
| `0x0FACAB19` | `sceIoWriteAsync`   | `fd`, `data`, `size`                                                | 0                                   |
| `0x71B19E77` | `sceIoLseekAsync`   | `fd`, `offset`, `whence`                                            | 0                                   |
| `0x3251EA56` | `sceIoPollAsync`    | `fd`, `result`                                                      | 0 when complete, 1 while running    |
| `0xE23EEC33` | `sceIoWaitAsync`    | `fd`, `result`                                                      | 0                                   |
| `0x35DBD746` | `sceIoWaitAsyncCB`  | `fd`, `result`                                                      | 0                                   |
| `0xCB05F8D6` | `sceIoGetAsyncStat` | `fd`, `poll`, `result`                                              | 0 when complete, 1 while running    |

### sceIoOpen

`sceIoOpen` opens the file named `filename` with access and creation `flags`, applying `mode` as the file permissions when creating a new file. It returns a non-negative file descriptor on success or `SCE_ERROR_ERRNO_ENOENT` (`0x80010002`) when the file does not exist. A filename consists of a device name with its unit number, a colon and the path within that device, such as `host0:file.bin` or `disc0:/PSP_GAME/USRDIR/movie.pmf`. Omitting the unit number selects unit 0, so `tty:` refers to the same device as `tty0:`.

`flags` holds exactly 1 access mode, optionally combined with modifier bits. Devices may ignore or reject modifiers they do not support.

| Value        | Name           | Description                                                                |
| ------------ | -------------- | -------------------------------------------------------------------------- |
| `0x00000001` | `SCE_O_RDONLY` | Open for reading only                                                      |
| `0x00000002` | `SCE_O_WRONLY` | Open for writing only                                                      |
| `0x00000003` | `SCE_O_RDWR`   | Open for reading and writing                                               |
| `0x00000100` | `SCE_O_APPEND` | Perform every write at the end of the file                                 |
| `0x00000200` | `SCE_O_CREAT`  | Create the file if it does not exist                                       |
| `0x00000400` | `SCE_O_TRUNC`  | Discard the contents of a file opened for writing                          |
| `0x00000800` | `SCE_O_EXCL`   | Fail if the file already exists when combined with `SCE_O_CREAT`           |
| `0x01000000` | `SCE_O_FDEXCL` | Fail when a thread other than the opening thread uses the file descriptor  |
| `0x02000000` | `SCE_O_PWLOCK` | Prevent power state changes from the open until the file descriptor closes |

### sceIoRead

`sceIoRead` reads up to `size` bytes from the open file descriptor `fd` into `buffer` and returns the number of bytes read.

### sceIoWrite

`sceIoWrite` writes up to `size` bytes from `data` to the open file descriptor `fd` and returns the number of bytes written.

### sceIoDevctl

`sceIoDevctl` sends a driver-specific `command` to `device` with an `input_size` byte parameter buffer at `input` and an `output_size` byte response buffer at `output`.

### sceIoChdir

`sceIoChdir` changes the current directory of the device named in `dirname` and returns 0 on success.

### sceIoLseek32

`sceIoLseek32` moves the read and write position of file descriptor `fd` by the signed 32 bit `offset` relative to the origin selected by `whence` and returns the resulting 32 bit byte offset from the start of the file. It returns a negative error code such as `SCE_KERNEL_ERROR_BADF` (`0x80020323`) when `fd` is not an open descriptor or when the seek fails.

| Value | Name           | Origin                       |
| ----- | -------------- | ---------------------------- |
| 0     | `SCE_SEEK_SET` | Start of the file            |
| 1     | `SCE_SEEK_CUR` | Current position in the file |
| 2     | `SCE_SEEK_END` | End of the file              |

### sceIoLseek

`sceIoLseek` is the 64 bit form of [`sceIoLseek32`](#sceiolseek32). It takes a signed 64 bit `offset` with the same `whence` origins and returns the resulting position as a 64 bit byte offset from the start of the file.

### sceIoClose

`sceIoClose` closes the file descriptor `fd` returned by `sceIoOpen`, returning 0 on success or `SCE_KERNEL_ERROR_BADF` (`0x80020323`) when `fd` is not open.

### sceIoDopen

`sceIoDopen` opens the directory `dirname` and returns a non-negative descriptor for listing its entries or `SCE_ERROR_ERRNO_ENOENT` (`0x80010002`) when the directory does not exist.

### sceIoDclose

`sceIoDclose` closes the directory descriptor `fd` returned by `sceIoDopen`, returning 0 on success or `SCE_KERNEL_ERROR_BADF` (`0x80020323`) when `fd` is not open.

### sceIoGetstat

`sceIoGetstat` writes the status of the file or directory `name` into the 88 byte `SceIoStat` structure at `status` and returns 0. It returns a negative driver error code such as `SCE_ERROR_ERRNO_ENOENT` (`0x80010002`) when the file does not exist.

| Offset | Size (bytes) | Field        | Description                                |
| ------ | ------------ | ------------ | ------------------------------------------ |
| `0x00` | 4            | `st_mode`    | File type and access permissions           |
| `0x04` | 4            | `st_attr`    | Attributes specific to the device          |
| `0x08` | 8            | `st_size`    | File size in bytes                         |
| `0x10` | 16           | `st_ctime`   | Creation time as `ScePspDateTime`          |
| `0x20` | 16           | `st_atime`   | Last access time as `ScePspDateTime`       |
| `0x30` | 16           | `st_mtime`   | Last modification time as `ScePspDateTime` |
| `0x40` | 24           | `st_private` | 6 words specific to the device             |

Bits 15:12 of `st_mode` hold the file type. Bits 8:0 hold the read, write and execute permissions of the owner, group and others in the octal layout known from Unix, from `0400` for owner read down to `0001` for others execute.

| Value    | Name           | File type     |
| -------- | -------------- | ------------- |
| `0x1000` | `SCE_STM_FDIR` | Directory     |
| `0x2000` | `SCE_STM_FREG` | Regular file  |
| `0x4000` | `SCE_STM_FLNK` | Symbolic link |

Each time is a 16 byte `ScePspDateTime`, which is all zero when the device does not record that time.

### Asynchronous I/O

`sceIoOpenAsync`, `sceIoCloseAsync`, `sceIoReadAsync`, `sceIoWriteAsync` and `sceIoLseekAsync` hand the same operation as their synchronous counterparts to a worker thread and return without waiting for it. The I/O file manager creates this thread, named `SceIofileAsync`, for each descriptor on its first asynchronous request. The calling thread later collects the outcome with `sceIoPollAsync`, `sceIoWaitAsync` or `sceIoWaitAsyncCB`, which store the value the synchronous function would have returned as a signed 64 bit `SceIores` at `result`. This is the file descriptor for an open, the byte count for a read or write, the new 64 bit file position for a seek and 0 for a close. A failed operation stores a negative error code instead.

`sceIoOpenAsync` returns a file descriptor as soon as it can allocate one and looks for the file only afterwards, so opening a missing file still returns a valid descriptor. The error then arrives in `result` and collecting it frees the descriptor. The call fails immediately with `SCE_KERNEL_ERROR_MFILE` (`0x80020320`) when no descriptor is free or with `SCE_KERNEL_ERROR_NODEV` (`0x80020321`) when the device does not exist. `sceIoCloseAsync` likewise only queues the close. The worker thread closes the file but leaves the descriptor allocated. The descriptor is freed only when `sceIoPollAsync`, `sceIoWaitAsync`, `sceIoWaitAsyncCB` or `sceIoGetAsyncStat` collects the result, however long the close finished before that. A synchronous `sceIoClose` on the descriptor in the meantime fails with `SCE_KERNEL_ERROR_ASYNC_BUSY` (`0x80020329`) for programs built with an SDK newer than 2.06. That is why a program polls or waits on a descriptor after closing it. A close that fails leaves the descriptor open and only delivers the error code.

The other submit functions return 0 when the request is accepted, `SCE_KERNEL_ERROR_BADF` (`0x80020323`) for an invalid descriptor and `SCE_KERNEL_ERROR_ASYNC_BUSY` (`0x80020329`) while the result of an earlier request on the same descriptor has not been collected yet, even when that request has already finished.

`sceIoWaitAsync` blocks until the request completes, stores the result and returns 0. `sceIoWaitAsyncCB` waits in the same way and also runs callbacks notified to the thread during the wait. `sceIoPollAsync` never blocks. It returns 1 and leaves `result` unchanged while the request is still running. `sceIoGetAsyncStat` behaves like `sceIoPollAsync` when `poll` is nonzero and like `sceIoWaitAsync` when `poll` is 0. All 4 return `SCE_KERNEL_ERROR_BADF` for an invalid descriptor and `SCE_KERNEL_ERROR_NOASYNC` (`0x8002032A`) when it has no request whose result is still uncollected. This covers a descriptor that never made an asynchronous request as well as one whose last result was already collected. A `result` pointer outside the caller's address space returns `SCE_KERNEL_ERROR_ILLEGAL_ADDR` (`0x800200D3`), as does a NULL `result` for programs built with an SDK newer than 5.06. The worker thread needs CPU time to finish the request, so a thread that polls has to yield between polls, such as with a thread delay or a VBlank wait. Otherwise the request never completes.

| Offset | Size (bytes) | Field         |
| ------ | ------------ | ------------- |
| `0x00` | 2            | `year`        |
| `0x02` | 2            | `month`       |
| `0x04` | 2            | `day`         |
| `0x06` | 2            | `hour`        |
| `0x08` | 2            | `minute`      |
| `0x0A` | 2            | `second`      |
| `0x0C` | 4            | `microsecond` |

For a file on a UMD, the 1st word of `st_private` holds the logical sector at which the file starts. Programs use it to read the file's sectors directly (see [UMD Disc Images](Executables.md#umd-disc-images)).

## StdioForUser

| NID          | Function          | Arguments | Result                             |
| ------------ | ----------------- | --------- | ---------------------------------- |
| `0x172D316E` | `sceKernelStdin`  | none      | File descriptor of standard input  |
| `0xA6BAB2E9` | `sceKernelStdout` | none      | File descriptor of standard output |
| `0xF78BA90A` | `sceKernelStderr` | none      | File descriptor of standard error  |

The standard streams use file descriptor 0 for input, 1 for output and 2 for errors. Programs pass these descriptors to `sceIoRead` and `sceIoWrite` like any other file descriptor.

## LoadExecForUser

| NID          | Function                        | Arguments     | Result |
| ------------ | ------------------------------- | ------------- | ------ |
| `0x4AC57943` | `sceKernelRegisterExitCallback` | `callback_id` | 0      |

`sceKernelRegisterExitCallback` registers the callback that runs when the user chooses to exit the game from the HOME menu.

## ModuleMgrForUser

| NID          | Function               | Arguments                                           | Result         |
| ------------ | ---------------------- | --------------------------------------------------- | -------------- |
| `0x977DE386` | `sceKernelLoadModule`  | `path`, `flags`, `option`                           | Module ID      |
| `0x50F0C1EC` | `sceKernelStartModule` | `module_id`, `arg_size`, `args`, `result`, `option` | Module ID or 0 |

### sceKernelLoadModule

`sceKernelLoadModule` loads the PRX module in the file at `path` into memory, relocates it and links its imports (see [ELF Executables and PRX Modules](Executables.md#elf-executables-and-prx-modules)). It returns a positive module ID but does not run any of the module's code. `flags` has no defined values and is 0. `option` is NULL or points to a `SceKernelLMOption` structure whose first word holds the structure size, and a wrong size fails with `SCE_KERNEL_ERROR_ILLEGAL_SIZE` (`0x800201BC`). A missing file fails with `SCE_KERNEL_ERROR_NOFILE` (`0x8002012F`).

### sceKernelStartModule

`sceKernelStartModule` runs the start entry of a module loaded by `sceKernelLoadModule` in a new thread and passes it `arg_size` and the `arg_size` bytes at `args` like `sceKernelStartThread` does. The calling thread waits until the start entry returns and its return value is stored at `result` unless `result` is NULL. A start entry that returns 0 (`SCE_KERNEL_START_RESIDENT`) keeps the module in memory and the call returns the module ID. A start entry that returns 1 (`SCE_KERNEL_START_NO_RESIDENT`) does not keep the module resident and the call returns 0. A module starts only once, and calling the module manager on the same module from inside its start entry deadlocks.

`option` is NULL or points to a `SceKernelSMOption` structure that configures the start thread.

| Offset | Size (bytes) | Description                                             |
| ------ | ------------ | ------------------------------------------------------- |
| `0x00` | 4            | Structure size                                          |
| `0x04` | 4            | Memory partition of the stack                           |
| `0x08` | 4            | Stack size in bytes, where 0 selects the system default |
| `0x0C` | 4            | Thread priority                                         |
| `0x10` | 4            | Thread attributes                                       |

## UtilsForUser

| NID          | Function                    | Arguments             | Result |
| ------------ | --------------------------- | --------------------- | ------ |
| `0x71EC4271` | `sceKernelLibcGettimeofday` | `timeval`, `timezone` | 0      |

`sceKernelLibcGettimeofday` writes the current time into the 8 byte `timeval` structure and returns 0.

| Offset | Size (bytes) | Description  |
| ------ | ------------ | ------------ |
| `0x00` | 4            | Seconds      |
| `0x04` | 4            | Microseconds |

## sceDisplay

| NID          | Function                    | Arguments                                                       | Result |
| ------------ | --------------------------- | --------------------------------------------------------------- | ------ |
| `0x0E20F177` | `sceDisplaySetMode`         | `mode`, `width`, `height`                                       | 0      |
| `0x289D82FE` | `sceDisplaySetFrameBuf`     | `frame_buffer`, `buffer_width`, `pixel_format`, `update_timing` | 0      |
| `0x984C27E7` | `sceDisplayWaitVblankStart` | none                                                            | 0      |

### sceDisplaySetMode

`sceDisplaySetMode` sets the display output `mode` (`0` for `SCE_DISPLAY_MODE_LCD`) and dimensions `width` (a multiple of 8) by `height` (see [Display](Display.md)). Switching modes outside vertical blanking blocks until the start of the next vertical blanking interval.

### sceDisplaySetFrameBuf

`sceDisplaySetFrameBuf` configures the displayed framebuffer, where `frame_buffer` points to the top left pixel (or NULL with `buffer_width` set to 0 to black out the screen), `buffer_width` gives the row stride in pixels as a multiple of 64, `pixel_format` selects the pixel layout and `update_timing` chooses whether the change takes effect on the next horizontal sync (`0`) or next vertical blanking interval (`1`) (see [Display](Display.md#framebuffer)).

### sceDisplayWaitVblankStart

`sceDisplayWaitVblankStart` places the calling thread in the WAIT state until the start of the next vertical blanking interval, even if vertical blanking is already in progress, without executing thread callbacks during the wait.

## sceGe_user

| NID          | Function                   | Arguments                             | Result                                   |
| ------------ | -------------------------- | ------------------------------------- | ---------------------------------------- |
| `0xA4FC06A4` | `sceGeSetCallback`         | `callback_data`                       | Callback ID                              |
| `0xAB49E76A` | `sceGeListEnQueue`         | `list`, `stall`, `callback_id`, `opt` | Display list ID                          |
| `0xE0D68148` | `sceGeListUpdateStallAddr` | `list_id`, `stall`                    | 0                                        |
| `0xE47E40E4` | `sceGeEdramGetAddr`        | none                                  | Physical address of the GE's local eDRAM |

### sceGeEdramGetAddr

`sceGeEdramGetAddr` returns the physical address at which the CPU reaches the graphics engine's local eDRAM. Used directly as a virtual address it lies in the cached user space (see [Address Space](index.md#address-space)). Adding `0x40000000` gives the uncached view.

### sceGeListEnQueue

`sceGeListEnQueue` appends a display list starting at `list` to the graphics engine queue and returns a non-negative display list ID, with up to 63 IDs in use simultaneously (see [Graphics Engine](GE.md#display-lists)). An ID stays in use after its list completes and remains valid for `sceGeListSync` until a blocking `sceGeDrawSync` call releases it. When all IDs are in use the call fails with a negative error code. Execution pauses when the read address reaches `stall` or runs without stalling when `stall` is NULL. Passing a valid `callback_id` from `sceGeSetCallback` attaches its signal and finish handlers to the list while a negative value disables callbacks. `opt` optionally points to a `SceGeListOptParam` structure for context saving or extended signal call stacks (or NULL when neither is needed).

### sceGeListUpdateStallAddr

`sceGeListUpdateStallAddr` updates the stall address of the queued display list `list_id` to `stall` and returns 0. If the list is already running it overwrites the hardware stall register immediately, while for a list that has not started yet it updates the initial stall address.

### sceGeSetCallback

`sceGeSetCallback` registers a pair of graphics engine interrupt handlers described by the 16 byte `SceGeCbParam` structure at `callback_data` and returns a non-negative callback ID. Up to 16 callback sets can be registered simultaneously.

| Offset | Size (bytes) | Description                   |
| ------ | ------------ | ----------------------------- |
| `0x00` | 4            | Signal callback function      |
| `0x04` | 4            | Signal callback user argument |
| `0x08` | 4            | Finish callback function      |
| `0x0C` | 4            | Finish callback user argument |

When a display list completes a `FINISH` followed by `END` and has a non-null finish callback, the kernel invokes that handler in interrupt context with the low 16 bits of the `FINISH` command as the 1st argument, the registered user argument as the 2nd and the display list address where the list ended as the 3rd.

## sceCtrl

| NID          | Function                    | Arguments           | Result                 |
| ------------ | --------------------------- | ------------------- | ---------------------- |
| `0x6A2774F3` | `sceCtrlSetSamplingCycle`   | `cycle`             | Previous period        |
| `0x1F803938` | `sceCtrlReadBufferPositive` | `pad_data`, `count` | Number of samples read |

`sceCtrlSetSamplingCycle` sets the sampling period to `cycle` microseconds, which must be 0 or lie between 5555 and 20000 (see [Controller](Controller.md)). It returns the previous period or a negative error code.

`sceCtrlReadBufferPositive` reads up to `count` (1 to 64) unread controller samples into the `SceCtrlData` array at `pad_data` in positive logic, advancing the service read pointer across its 64 sample buffer (see [Controller](Controller.md)). If no new sample has been recorded since the previous read, the calling thread blocks until the next sample arrives, so a successful call always returns between 1 and `count`.

## sceAudio

| NID          | Function                        | Arguments                                          | Result         |
| ------------ | ------------------------------- | -------------------------------------------------- | -------------- |
| `0x5EC81C55` | `sceAudioChReserve`             | `channel`, `sample_count`, `format`                | Channel number |
| `0x136CAF51` | `sceAudioOutputBlocking`        | `channel`, `volume`, `buffer`                      | Sample count   |
| `0x13F592BC` | `sceAudioOutputPannedBlocking`  | `channel`, `left_volume`, `right_volume`, `buffer` | Sample count   |
| `0x01562BA3` | `sceAudioOutput2Reserve`        | `sample_count`                                     | 0              |
| `0x2D53F36E` | `sceAudioOutput2OutputBlocking` | `volume`, `buffer`                                 | Sample count   |

### sceAudioChReserve

`sceAudioChReserve` reserves output channel `channel` (0 to 7) or the lowest free channel when `channel` is -1 for buffers of `sample_count` sample frames in `format` and returns the channel number (see [Audio](Audio.md)).

| Value        | Name                             | Condition                                                      |
| ------------ | -------------------------------- | -------------------------------------------------------------- |
| `0x80260003` | `SCE_AUDIO_ERROR_INVALID_CH`     | `channel` is out of range or already reserved                  |
| `0x80260005` | `SCE_AUDIO_ERROR_NOT_FOUND`      | `channel` is -1 and all 8 channels are reserved                |
| `0x80260006` | `SCE_AUDIO_ERROR_INVALID_SIZE`   | `sample_count` is 0, not a multiple of 64 or larger than 65472 |
| `0x80260007` | `SCE_AUDIO_ERROR_INVALID_FORMAT` | `format` is neither stereo (`0x00`) nor mono (`0x10`)          |

### sceAudioOutputBlocking

`sceAudioOutputBlocking` plays the samples at `buffer` on `channel` with `volume` on both sides. It returns the channel's sample count once the channel has accepted the buffer and waits while the previous buffer still plays (see [Playing Buffers](Audio.md#playing-buffers)). A volume above `0xFFFF` fails with `SCE_AUDIO_ERROR_INVALID_VOLUME` (`0x8026000B`) and a channel number above 7 fails with `SCE_AUDIO_ERROR_INVALID_CH` (`0x80260003`).

### sceAudioOutputPannedBlocking

`sceAudioOutputPannedBlocking` behaves like `sceAudioOutputBlocking` with separate volumes for the left and right side.

### sceAudioOutput2Reserve

`sceAudioOutput2Reserve` reserves the simple audio output voice for buffers of `sample_count` stereo sample frames, between 17 and 4111, and returns 0 (see [Simple Audio Output](Audio.md#simple-audio-output)).

### sceAudioOutput2OutputBlocking

`sceAudioOutput2OutputBlocking` hands the stereo samples at `buffer` to the simple audio output voice with `volume` on both sides and returns the number of sample frames it registered. It waits while the driver cannot accept another buffer and returns once the buffer is registered, which is before it has played. `volume` ranges from 0 to `0xFFFFF`, which is 1 below 32 times the unity volume `0x8000`. A NULL `buffer` outputs nothing and waits until the buffers registered so far have played.

## sceUmdUser

| NID          | Function             | Arguments            | Result       |
| ------------ | -------------------- | -------------------- | ------------ |
| `0xC6183D47` | `sceUmdActivate`     | `mode`, `alias_name` | 0            |
| `0x46EBB729` | `sceUmdCheckMedium`  | none                 | 1 or 0       |
| `0x6B4A146C` | `sceUmdGetDriveStat` | none                 | Drive status |

### sceUmdActivate

`sceUmdActivate` activates the UMD drive and assigns the ISO 9660 file system on the disc to the device `alias_name`, which is `disc0:`. `mode` is `1` (`SCE_UMD_MODE_POWERON`), which also powers the drive on when it is off. A program calls it before it opens files on `disc0:`.

### sceUmdCheckMedium

`sceUmdCheckMedium` returns 1 (`SCE_TRUE`) when a disc is inserted and 0 (`SCE_FALSE`) when the drive is empty or its lid is open.

### sceUmdGetDriveStat

`sceUmdGetDriveStat` returns the drive status as a combination of the following bits. An inserted disc in a ready drive reports `0x12` (`SCE_UMD_MEDIA_IN` and `SCE_UMD_READY`). Once `sceUmdActivate` has activated the drive, `SCE_UMD_READABLE` joins them and the status becomes `0x32`.

| Bits | Name                | Meaning                                        |
| ---- | ------------------- | ---------------------------------------------- |
| 0    | `SCE_UMD_MEDIA_OUT` | No disc is inserted                            |
| 1    | `SCE_UMD_MEDIA_IN`  | A disc is inserted                             |
| 2    | `SCE_UMD_MEDIA_CHG` | A different disc than before has been inserted |
| 3    | `SCE_UMD_NOT_READY` | The drive is not ready                         |
| 4    | `SCE_UMD_READY`     | The drive is ready                             |
| 5    | `SCE_UMD_READABLE`  | The disc can be read                           |

## sceUtility

| NID          | Function                      | Arguments     | Result |
| ------------ | ----------------------------- | ------------- | ------ |
| `0xA5DA2406` | `sceUtilityGetSystemParamInt` | `id`, `value` | 0      |

`sceUtilityGetSystemParamInt` reads the integer system parameter selected by `id` and writes it to `value`.
