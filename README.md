# VE482 · Introduction to Operating Systems

Coursework in Unix process management and operating-system internals, with a small shell written in C and a MINIX 3 source tree used for the OS project.

| Project | What to explore |
| --- | --- |
| [Project 1 · mumsh](482p1/) | Command parsing, process creation, pipelines, input/output redirection, and the `cd` and `exit` built-ins |
| [Project 3 · MINIX 3](482p3/) | The course's OS source tree, including the scheduler, kernel, and user-space servers |

## Build and run mumsh

Use a Unix-like environment with Make and Clang. Run these commands from the repository root.

```bash
make -C 482p1
./482p1/mumsh
```

At the `mumsh $` prompt, try `echo hello | tr a-z A-Z`, then use `exit` to leave the shell. To use GCC for this build, set `CC=gcc` on the `make` command.

The implementation separates [parsing](482p1/parse.c) from [execution](482p1/execute.c).

## Explore MINIX 3

The scheduling server is under [`482p3/servers/sched/`](482p3/servers/sched/), with the kernel in [`482p3/kernel/`](482p3/kernel/). The tree includes its own [build wrapper](482p3/build.sh) and [license](482p3/LICENSE).
