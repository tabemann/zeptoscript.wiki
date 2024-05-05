## Introduction

zeptoscript has support for cooperative multitasking, also known as *coroutines*. These are found in the `zscript-task` module defined in `src/common/task.fs`. This is dependent upon queues in the `zscript-queue` module defined in `src/common/queue.fs`.

One important note about multitasking in zeptoscript is that there is no concept of a "task object". Tasks are simply *saved states*, which are similar but not identical to *continuations* à la Scheme, which are created each time they are *yielded*.

To start executing scheduled tasks one simply calls `start` ( -- ). This will only return when the last task terminates.

To *yield* the current task, to execute the next task in the task queue, one executes `yield` ( -- ). Note that this returns immediately if there are no queued tasks.

There are two ways to create a task. The first is to pass a thunk or saved state to `schedule` ( *xt* | *save* -- ), which places the new task at the rear of the task queue.

An example of this is:

```
zscript-task import

: run-test ( -- )
  [: 16 0 ?do i . 250 ms loop terminate ;] schedule
  start
;
```

Executing `run-test` outputs:

```
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15  ok
```

The second is to call `fork` ( -- *parent?* ), which creates a new task which will continue executing at the point that `fork` would return `false`, and which immediately returns `true` in the parent task. This can be seen here:

```
zscript-task import

: run-test ( -- )
  fork not if
    fork not if
      cr ." In child's child! " terminate
    else
      cr ." In child! " terminate
    then
  else
    cr ." In parent! "
    start
  then
;
```

Executing `run-test` outputs:

```
In parent! 
In child! 
In child's child!  ok
```

To terminate the current task one calls `terminate` ( -- ), as seen above. An example of the control flow provided by `fork`, `start`, and `terminate` is as follows:

```
zscript-task import

: run-test ( -- )
  fork not if ." BAR! " terminate then
  ." FOO! "
  start
  ." BAZ! "
;
```

Executing `run-test` outputs:

```
FOO! BAR! BAZ!  ok
```

## Blocking waits

A simple sort of blocking wait is the time delay. This is implemented through `wait-delay` ( *start-time* *delay* -- ), where *start-time* is the starting time in ticks, as given by `systick-counter` ( -- *ticks* ), and *delay* is the delay from that time in ticks. Note that one tick is equivalent to 100 microseconds. Note that time delays involve the current task being repeatedly yielded until the time represented by *start-time* plus *delay* is reached.

However, other kinds of blocking waits are possible. Unlike time delays, they do not involve repeatedly testing for a condition, but rather placing the current task in a queue with `block` ( *queue* -- ) and then removing a task from the queue and scheduling it with `wake` ( *queue* -- ).

A good example of this sort of blocking wait is those provided by message channels. When one *sends* a message to a message channel and the message channel is full, the current task is blocked and placed at the rear of the queue referred to by `chan-send-wait@`. Likewise, when one attempts to *receive* a message from a message channel and the message channel is empty, the current task is blocked and placed at the rear of the queue referred to by `chan-recv-wait@`. This is shown by the following in `src/common/channel.fs`:

```
\ Wait on sending a message on a channel
: wait-send { msg chan -- }
  begin
    chan chan-send-wait@ block
    chan chan-messages@ queue-size chan chan-max-size@ < if
      msg chan actual-send true
    else
      false
    then
  until
;

\ Wait on receiving a message from a channel
: wait-recv { chan -- msg }
  begin
    chan chan-recv-wait@ block
    chan chan-messages@ queue-empty? not if
      chan actual-recv true
    else
      false
    then
  until
;
```

Conversely, when a message channel with a blocked receiving task is sent to, or when a message channel with a blocked sending task is received from, the blocked receiving task or the blocked sending task is dequeued and then scheduled with `wake`, as illustrated by the following:

```
\ Wake a sending task for a channel
: wake-send { chan -- }
  chan chan-send-wait@ queue-empty? not
  chan chan-send-pending@ not and if
    true chan chan-send-pending!
    chan chan-send-wait@ wake
  then
;

\ Wake a receiving task for a channel
: wake-recv { chan -- }
  chan chan-recv-wait@ queue-empty? not
  chan chan-recv-pending@ not and if
    true chan chan-recv-pending!
    chan chan-recv-wait@ wake
  then
;

\ Actually send a message on a channel
: actual-send { msg chan -- }
  false chan chan-send-pending!
  msg chan chan-messages@ enqueue
  chan chan-send-count@ 1- chan chan-send-count!
  chan wake-recv
;

\ ...

\ Actually receive a message on a channel
: actual-recv { chan -- msg }
  chan chan-messages@ dequeue if
    false chan chan-recv-pending!
    chan chan-recv-count@ 1- chan chan-recv-count!
    chan wake-send
  else
    [: ." should not happen!" cr ;] ?raise
  then
;
```

## Joining

So you are probably wondering how on Earth you "join" a task when there is no such thing as a "task object". This is accomplished by creating a channel shared by both the task to be waited for and the waiting task, where the waiting task will receive on the channel for each task to be waited for. Note that the "size" of each channel must be at least as large as the number of tasks being waited for, so they will not block when they are about to terminate.

This is demonstrated by the following:

```
zscript-task import
zscript-chan import

3 constant join-count

: task-a { join-chan -- }
  fork not if
    16 0 ?do ." A: " i . 125 ms loop
    0 join-chan send
    terminate
  then
;

: task-b { join-chan -- }
  fork not if
    16 0 ?do ." B: " i . 250 ms loop
    0 join-chan send
    terminate
  then
;

: task-c { join-chan -- }
  fork not if
    16 0 ?do ." C: " i . 500 ms loop
    0 join-chan send
    terminate
  then
;

: done-task { join-chan -- }
  fork not if
    join-count 0 ?do join-chan recv drop loop
    ." DONE! "
    terminate
  then
;

: run-test ( -- )
  join-count make-chan { join-chan }
  join-chan task-a
  join-chan task-b
  join-chan task-c
  join-chan done-task
  start
;
```

When executed this outputs the following:

```
A: 0 B: 0 C: 0 A: 1 B: 1 A: 2 A: 3 B: 2 C: 1 A: 4 A: 5 B: 3 A: 6 A: 7 B: 4 C: 2 A: 8 A: 9 B: 5 A: 10 A: 11 B: 6 C: 3 A: 12 A: 13 B: 7 A: 14 A: 15 B: 8 C: 4 B: 9 B: 10 C: 5 B: 11 B: 12 C: 6 B: 13 B: 14 C: 7 B: 15 C: 8 C: 9 C: 10 C: 11 C: 12 C: 13 C: 14 C: 15 DONE!  ok
```

Here the tasks created by `task-a`, `task-b`, and `task-c` send messages on `join-chan` just before they call `terminate`, and the task created by `join-task` receives three messages, one for each of the tasks being joined, prior to printing `DONE!`.