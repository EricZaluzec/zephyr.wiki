## Kernel Basics ##

- Kernel is split between a nano-kernel & micro-kernel.<br>

- Micro-kernel handles the multitasking and others services like events, memory mapping, and memory pools.<br>

- Nanokernel executes highest priority procedures that deal with performance like interrupts. <br>

- Nanokernel uses lightweight threads that will execute a process that only performs one task at a time. <br>

- Each tasks from microkernel is passed through the lightweight threads of the nanokernel that serves as the microkernels scheduler. <br>

- Scheduler determines the highest priority task to be executed by the nanokernel. <br>

- When nanokernel is done with all threads, then it will look to see if there is a new task. <br>

- All low lvl scheduled handled by nanokernel which means helps takes initiative of the hardware interrupts. <br>

- Memory stacks are small. <br>

- Can use the nanokernel on it's own. 

- Other: 

    - CPU architecture independent
    - Minimal footprint — can run in as little as 10KB
    - Modular and scalable
    - Highly secure
    - Seemless connectivity, supporting a broad range of wireless and wired technologies
    - Open source kernel (and perhaps other components), released under the Apache v2.0 License 

## Building Zephyr Kernel ##

[Zephyr github](https://gerrit.zephyrproject.org/r/zephyr) went down. However, many open source forked reporitories ([Wind River Rocket](https://github.com/wind-river-rocket/kernel), [cfriedt](https://github.com/cfriedt/zephyr), [kraj](https://github.com/kraj/zephyr), etc).

No kernel yet for rpi2 or edison.

Using galileo for now.<br>
https://www.zephyrproject.org/doc/board/galileo.html


## Useful Links ##

[zephyr-a-tiny-open-source-iot-rtos](http://hackerboards.com/zephyr-a-tiny-open-source-iot-rtos/)