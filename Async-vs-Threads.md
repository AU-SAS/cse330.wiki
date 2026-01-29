# Doubt

Do I need multiple threads to do async ops? The reason I ask, every time I switch due to a different task to do async (not waiting for IO), do I need to start a new thread? Async is related to performance and multi-threading is also related to performance. DO I need to do both at the same time?

# Solution

No, you do not need multiple threads. One thread is enough to apply async operation. Async means switching tasks, while threads are for parallel execution. You can easily switch tasks on a single thread. This is the first level of optimization. Multiple threads can be used to bring further optimization by running things in parallel. That is why in real-world programs, async and threads are seen together. Programs using multiple threads for network performance always apply the first level of optimization that is async.

Async ops require a notification to bring back to the ongoing operation. This can be done simply with `callbacks`.

# TODO
1. add a page for Callbacks.

# Reference
Async programming manages tasks to avoid blocking (often on a single thread for I/O), while multithreading manages multiple worker threads for parallel execution (great for CPU-bound tasks on multi-core systems), though they can overlap; async focuses on efficiency, threading on parallelism, with async ideal for I/O-bound tasks and threading for CPU-bound, though frameworks blur lines with thread pools.