# Process Scheduling in Linux

## Introduction

A computer may have hundreds or thousands of processes and threads, but it normally has fewer logical processors than runnable tasks. The **scheduler** is the kernel component that decides:

1. which task may run on each CPU;
2. how long it may run;
3. when it must stop;
4. which task should run next.

The goal is not merely to distribute instructions, but to balance properties that sometimes compete with one another:

| Objective | Meaning |
| :--- | :--- |
| **Fairness** | Tasks with the same priority receive a reasonable share of CPU time. |
| **Throughput** | Time spent making decisions, switching contexts, and migrating tasks is minimized. |
| **Interactive response** | Applications such as terminals, graphical interfaces, and servers wake quickly. |
| **Productivity** | Long-running tasks make progress without too many interruptions. |
| **Real time** | Some tasks meet explicit deadlines or start within a known time limit. |
| **Energy efficiency** | The system avoids keeping CPUs active unnecessarily. |

Linux does not schedule only "processes." In the kernel, the schedulable unit is a **task**, represented by `task_struct`. Processes and threads both appear as tasks, although threads belonging to the same process may share memory, files, and signals.

## Basic Task States

A task can move through several states:

```text
                         termination
   RUNNABLE ───────────────────────► EXITING
      │  ▲
      │  │ selected by             │ I/O operation,
      │  │ the scheduler           │ wait, sleep, lock
      │  │                         ▼
      ▼  │                       SLEEPING
   RUNNING ─────────────────────────┘
       ▲                              task is awakened by an event
       └──────────────────────────────┘
```

- **`RUNNABLE`**: the task can run and is waiting for a CPU.
- **`RUNNING`**: the task is currently executing on a CPU.
- **`SLEEPING`** or blocked: the task is waiting for an event, I/O, a lock, or a timer. It does not consume CPU time.
- **Terminated**: the task no longer needs to run; its parent can collect its status through mechanisms such as `wait()`.
- **Stopped**: the task was suspended, for example by a signal such as `SIGSTOP`.

The exact names and internal states change between kernel versions; the model above describes their conceptual meaning.

## Main Parts of the Scheduler

### Run Queue

Each CPU normally maintains a **run queue**: a structure that contains the runnable tasks assigned to that processor. The queue also stores accounting information, such as:

- the task currently running;
- the number of runnable tasks;
- load information;
- data structures belonging to each scheduling class.

This is not a single global FIFO queue. Each CPU has scheduling state, and Linux attempts to distribute work through load balancing.

### Scheduling Classes

Linux supports several policies grouped into **classes**. When multiple tasks are runnable, the class with the highest precedence is evaluated first. In simplified form:

1. **Stop/deadline**: internal tasks of maximum urgency and policies with deadlines.
2. **Real time (`SCHED_FIFO` and `SCHED_RR`)**: take priority over normal tasks.
3. **Normal classes (`SCHED_NORMAL`, `SCHED_BATCH`, `SCHED_IDLE`)**: interactive processes, batch jobs, and low-importance tasks.

The normal class controls most user applications. A high-priority real-time task can prevent a normal task from running until it yields the CPU, blocks, or terminates.

### Quantum or Time Slice

A normal process does not keep the CPU indefinitely. The scheduler can take control away after the task consumes its **quantum**, or when a more important event occurs, such as an interrupt or the wake-up of a higher-priority task.

The effective duration depends on the policy, load, priority, task characteristics, and kernel version. It is not necessarily a fixed value visible to every task.

### Context Switch

A **context switch** suspends the current task and restores the state of another:

1. save its program counter, registers, and stack state;
2. record the decision in the scheduler's data structures;
3. select the next task;
4. switch the stack and, when necessary, the address space;
5. resume the next task from where it stopped.

If two threads share the same process, switching between them can preserve the address space. Switching between different processes also requires changing the active address translation, which can involve page-table changes, TLB invalidations, and other costs.

## When the Scheduler Runs

The scheduler can make a decision when:

- a task terminates;
- a task blocks while waiting for I/O or a resource;
- a task sleeps voluntarily;
- a quantum expires;
- an interrupt or timer fires;
- a blocked task wakes up;
- priority or CPU affinity changes;
- a new task is created;
- the system redistributes load among CPUs.

An interrupt does not always cause a task switch. In many cases, the kernel checks whether the current task should be replaced using the `TIF_NEED_RESCHED` flag.

The central procedure can be summarized as follows:

```c
void schedule(void)
{
    struct task_struct *current = get_current();
    struct task_struct *next = pick_next_task();

    if (next != current)
        context_switch(current, next);
}
```

The real code is more complex: it disables interrupts in critical sections, coordinates CPUs, handles migration policies, updates statistics, and serves different classes.

---

## Basic Algorithm: Round Robin

**Round Robin** is useful for understanding preemptive scheduling and shared CPU use. Each runnable task waits in a circular queue. The first task receives a quantum; when that time ends:

- if the task has finished, it is removed;
- if it has blocked, it is removed from the runnable queue until it wakes up;
- if it can still run, it returns to the end of the queue;
- the scheduler selects the next task.

### Pseudocode

```text
INITIALIZE run_queue as a FIFO queue
quantum <- Q

WHILE tasks exist:
    task <- REMOVE_FIRST(run_queue)

    task_state <- RUN(task, at_most = quantum)

    IF task_state == RUNNABLE:
        INSERT_AT_END(run_queue, task)
    IF task_state == BLOCKED:
        WAIT_FOR_EVENT(task)
```

### Example

Assume one CPU, a 4 ms quantum, and three tasks arriving at the same time:

| Task | Total time |
| :---: | ---: |
| A | 6 ms |
| B | 4 ms |
| C | 2 ms |

A Round Robin execution could look like this:

```text
0 ms      4 ms      8 ms      10 ms     12 ms
|--- A ---|--- B ---|--- C ---|--- A ---|
```

The completion times would be 10 ms for C, 8 ms for B, and 12 ms for A. Every task makes progress regularly, and no task monopolizes the processor.

### Advantages and Disadvantages

| Advantages | Disadvantages |
| :--- | :--- |
| Simple to implement and understand. | It does not distinguish between interactive and long-running tasks. |
| Prevents starvation while a task remains runnable. | All tasks at the same level receive similar quanta even when their importance differs. |
| Provides reasonable latency for multiple tasks. | A very small quantum causes too many context switches. |
| Suitable as a conceptual foundation. | A large quantum resembles a FIFO queue and worsens responsiveness. |

Linux does not use Round Robin as the general algorithm for normal tasks. It does use a variant through `SCHED_RR` for real-time tasks at the same priority, although class and priority selection still occur first.

---

## Modern Linux Algorithm: EEVDF

Modern Linux kernels use **EEVDF (Earliest Eligible Virtual Deadline First)** as the primary scheduler for normal tasks. It replaced CFS as the default implementation in Linux 6.6. Before EEVDF, CFS popularized the idea of accounting for CPU time through **virtual time**.

This change did not mean that Linux abandoned every CFS concept. EEVDF retains proportional sharing and task weights, but adds more explicit concepts for calculating when a task is eligible and which virtual deadline it has.

### Proportional Sharing

Every normal task has a `nice` value between -20 and 19:

- a lower `nice` value indicates greater preference;
- a higher `nice` value indicates less preference;
- the value is converted into a **weight**.

For example, if two tasks A and B remain runnable during the same period:

- A has twice B's weight;
- over a sufficiently long interval, A should receive approximately two units of CPU time for every unit received by B.

This does not guarantee an exact instantaneous division. It is a proportion that is measured and corrected over time.

### Virtual Time and `lag`

EEVDF attempts to maintain a fair relationship between the CPU time a task received and the CPU time it was due. A useful, simplified idea is:

```text
task lag = ideal CPU time the task should have received
         - CPU time the task actually received
```

- A positive `lag` means the task received less CPU time than its ideal share.
- A negative `lag` means the task received more than it was due.
- A task can compete again when it satisfies the eligibility criterion.

These values are more complex than a simple subtraction expressed in milliseconds: Linux scales them using weights and virtual time so that tasks with different priorities can be compared consistently.

### Virtual Deadline

The scheduler assigns each task a virtual deadline related to:

- its CPU debt or advantage;
- the proportional amount of CPU time it requests;
- the length of the execution portion granted to it.

Among eligible tasks, EEVDF selects the one with the **earliest virtual deadline**. The algorithm's name summarizes its central rule:

```text
choose the eligible task with the nearest virtual deadline
```

This is not a wall-clock deadline such as "finish by 20:00:00." It is a value in the scheduling model used to order execution.

### Simplified Pseudocode

```text
FOR EACH task that should be in the queue:
    update its virtual time and lag
    calculate its virtual deadline

IF a new task must be selected:
    eligible <- tasks whose lag allows them to compete
    next <- the eligible task with the earliest virtual deadline
    run next
```

In practice, Linux uses ordered data structures to make selection and updates efficient. It also considers wake-ups, preemption, migrations, control hierarchy, task groups, CPU affinity, and other scheduling classes.

### Conceptual Example

Assume that A and B have the same weight. The ideal result is for each task to receive half of the available CPU time:

```text
0       5       10      15      20 ms
|-- A --|-- B --|-- A --|-- B --|
```

EEVDF does not need to switch exactly every 5 ms. After A runs, its `lag` decreases and its accounting state changes; B takes a more favorable position. This mechanism allows the scheduler to select a subsequent execution interval and more flexible deadlines without abandoning proportional fairness.

For a task C with twice A's weight, Linux aims to ensure that, under sustained load:

```text
C's CPU time ≈ 2 × A's CPU time
```

This is not an absolute CPU reservation. If C blocks or sleeps, A can receive additional time. When C becomes runnable again, the scheduler considers its state to resume contention fairly.

### What Improved over CFS?

| Aspect | CFS | EEVDF |
| :--- | :--- | :--- |
| Main selection criterion | The lowest `vruntime`, meaning the task that has proportionally received the least CPU time. | The eligible task with the earliest virtual deadline. |
| Slice control | Based on virtual time and execution shares derived from the model. | The requested duration and deadline can be represented more directly. |
| Requested latency | Depended on the scheduler's general dynamics and additional adjustments. | A runtime deadline can model explicit latency needs more precisely. |
| Sharing | Proportional according to weight. | Still proportional according to weight. |

EEVDF alone is not a strict real-time system. Normal tasks still share resources and remain subject to load; hard guarantees require suitable policies, budgets, and real-time analysis.

### Related Interfaces

Processes can use `sched_setattr(2)` to request scheduling parameters, including `sched_runtime`, `sched_deadline`, and `sched_period`, for the `SCHED_DEADLINE` policy. Policy changes are restricted according to user privileges and system configuration.

Conceptually, EEVDF separates two requirements:

- **how much proportional CPU time a task deserves**;
- **when it should receive that time to maintain good latency**.

This combination explains why it is considered more flexible than a FIFO queue or Round Robin.

---

## Multiprocessor Systems

On multicore hardware, there is a scheduler for each CPU and an additional problem: deciding where to run each task.

### Affinity

Affinity defines which CPUs are allowed to run a task. It can be inspected or changed using `taskset` and the affinity APIs. The scheduler cannot ignore this restriction, even if a CPU outside the permitted set is idle.

### Load Balancing

Linux compares the load across CPUs and scheduling domains. When an imbalance exists, it can:

- wake a task on a nearby or idle CPU;
- migrate it to another CPU;
- move work within the same cache complex before crossing to other cores;
- consolidate load to save energy;
- spread load when contention harms performance.

Moving a task has a cost. If a task recently ran on one CPU, its data may still be warm in the caches, and its TLB may still contain useful translations. Moving it too soon can cause more cache misses and reduce performance, so the load balancer avoids constant migrations without benefit.

## Controlling Scheduling from User Space

Several common tools can be used to inspect or adjust scheduling:

```bash
# Set a nice value for a new command
nice -n 10 ./program

# Change the nice value of a PID
renice 5 -p 1234

# Run only on selected CPUs
taskset -c 0-3 ./program

# Inspect policy, priority, and affinity
chrt -p 1234
taskset -p 1234
```

`nice` changes the proportion of CPU time assigned among normal tasks; it does not provide an absolute guarantee. `chrt` can select policies such as real time, but increasing their priority requires care: a poorly designed `SCHED_FIFO` task can prevent lower-priority tasks from running for a long time.

## Cgroups and Task Groups

Not every decision is made for an individual task. Linux can group tasks through **cgroups** and apply group scheduling. This makes it possible to distribute CPU time among services, containers, or user sessions.

For example, two containers can be assigned different weights. Sharing occurs first among groups and then among the tasks in each group. This prevents a container with thousands of threads from monopolizing the CPU simply because it has more schedulable entities.

## Complete Scheduling Decision

A simplified version of the cycle is:

1. A runnable task enters the run queue of a CPU.
2. The scheduler accounts for its accumulated time and priority attributes.
3. When a scheduling decision is required, each policy class offers its best candidate according to its hierarchy.
4. The scheduler selects a task from the class with precedence.
5. If it differs from the current task, a context switch occurs.
6. The new task runs until it blocks, terminates, is preempted, or another rescheduling condition occurs.
7. Periodically, the kernel updates load information and may balance tasks among CPUs.

```text
create/wake
      │
      ▼
  RUNNABLE
      │
      ├──► select candidate
      │           │
      ▼           ▼
  context switch and execution
      │
      ├── blocked ───► wait for event ───► wake ─────────┐
      ├── terminated ► EXITING                           │
      └── preempted ─► update accounting ───────────────┘
```

## Summary

The Linux scheduler turns many simultaneous execution requests into finite decisions for each CPU. Round Robin illustrates the basic concepts of queues, quanta, preemption, and fairness. A real system, however, must incorporate priorities, I/O timing, multiple CPUs, energy use, task groups, and special policies.

For normal tasks, EEVDF modernizes proportional sharing. It uses weights, eligibility, `lag`, and virtual deadlines to decide not only how much CPU time a task deserves, but also when it should receive that time. Real-time classes, affinity restrictions, load balancing, and cgroup accounting coexist on top of this foundation.
