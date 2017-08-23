CountDownLatch:
线程倒计时协调器，AQS,

CyclicBarrier
栅栏，ReentrantLock（AQS）

Cemaphore
信号量，AQS

Exchanger
数据交换，同步队列

UnSafe
java不能直接访问操作系统底层，而是通过本地方法来访问。Unsafe类提供了硬件级别的原子操作，主要提供了以下功能：通过Unsafe类可以分配内存，可以释放内存；可以定位对象某字段的内存位置，也可以修改对象的字段值，即使它是私有的；挂起与恢复;CAS操作;

CopyOnWriteArrayList
类似读写分离的思想，对添加新元素加锁，复制出一个新的集合，将新的元素添加到新的集合中，再将原容器的引用指向新的容器。

CopyOnWriteArraySet
类似读写分离的思想，对添加新元素加锁，复制出一个新的集合，将新的元素添加到新的集合中，再将原容器的引用指向新的容器。

ArrayBlockingQueue
有界阻塞队列

LinkedBlockingQueue
无界阻塞队列，FixedThreadPool，SingleThreadExecutor

SynchronousQueue
阻塞队列，其中每个 put 必须等待一个 take，CachedThreadPool

AbstractQueuedSynchronizer （AQS）
为实现依赖于先进先出 (FIFO) 等待队列的阻塞锁和相关同步器（信号量、事件，等等）提供一个框架,
同步阻塞队列  LockSuport

ConcurrentLinkedQueue
CAS来实现，是非阻塞式的“lock-free”实现

ConcurrentHashMap
CAS来实现 分段锁（segment）



ThreadPoolExecutor
ThreadPoolExecutor 的内部工作原理，整个思路总结起来就是 5 句话：
1.  如果当前池大小 poolSize 小于 corePoolSize ，则创建新线程执行任务。
2.  如果当前池大小 poolSize 大于 corePoolSize ，且等待队列未满，则进入等待队列
3.  如果当前池大小 poolSize 大于 corePoolSize 且小于 maximumPoolSize ，且等待队列已满，则创建新线程执行任务。
4.  如果当前池大小 poolSize 大于 corePoolSize 且大于 maximumPoolSize ，且等待队列已满，则调用拒绝策略来处理该任务。
5.  线程池里的每个线程执行完任务后不会立刻退出，而是会去检查下等待队列里是否还有线程任务需要执行，如果在 keepAliveTime 里等不到新的任务了，那么线程就会退出。
排队有三种通用策略：
直接提交。工作队列的默认选项是SynchronousQueue，它将任务直接提交给线程而不保持它们。在此，如果不存在可用于立即运行任务的线程，则试图把任务加入队列将失败，因此会构造一个新的线程。此策略可以避免在处理可能具有内部依赖性的请求集时出现锁。直接提交通常要求无界 maximumPoolSizes 以避免拒绝新提交的任务。当命令以超过队列所能处理的平均数连续到达时，此策略允许无界线程具有增长的可能性。
无界队列。使用无界队列（例如，不具有预定义容量的LinkedBlockingQueue）将导致在所有 corePoolSize 线程都忙时新任务在队列中等待。这样，创建的线程就不会超过 corePoolSize。（因此，maximumPoolSize 的值也就无效了。）当每个任务完全独立于其他任务，即任务执行互不影响时，适合于使用无界队列；例如，在 Web 页服务器中。这种排队可用于处理瞬态突发请求，当命令以超过队列所能处理的平均数连续到达时，此策略允许无界线程具有增长的可能性。
有界队列。当使用有限的 maximumPoolSizes 时，有界队列（如ArrayBlockingQueue）有助于防止资源耗尽，但是可能较难调整和控制。队列大小和最大池大小可能需要相互折衷：使用大型队列和小型池可以最大限度地降低 CPU 使用率、操作系统资源和上下文切换开销，但是可能导致人工降低吞吐量。如果任务频繁阻塞（例如，如果它们是 I/O 边界），则系统可能为超过您许可的更多线程安排时间。使用小型队列通常要求较大的池大小，CPU 使用率较高，但是可能遇到不可接受的调度开销，这样也会降低吞吐量。
ThreadFactory 和 RejectedExecutionHandler是ThreadPoolExecutor的两个属性，也 可以认为是两个简单的扩展点. ThreadFactory 是创建线程的工厂。默认的线程工厂会创建一个带有“ pool-poolNumber-thread-threadNumber ”为名字的线程，如果我们有特别的需要，如线程组命名、优先级等，可以定制自己的ThreadFactory 。
RejectedExecutionHandler 是拒绝的策略。常见有以下几种：
AbortPolicy ：不执行，会抛出 RejectedExecutionException 异常。
CallerRunsPolicy ：由调用者（调用线程池的主线程）执行。
DiscardOldestPolicy ：抛弃等待队列中最老的。
DiscardPolicy: 不做任何处理，即抛弃当前任务。
ScheduleThreadPoolExecutor 是对ThreadPoolExecutor的集成。增加了定时触发线程任务的功能。需要注意从内部实现看，ScheduleThreadPoolExecutor 使用的是  corePoolSize  线程和一个无界队列的固定大小的池，所以调整 maximumPoolSize  没有效果。无界队列是一个内部自定义的 DelayedWorkQueue 。